# Case SEQ/UNICAMP — Agente de Pré-Dimensionamento e Segurança

Workflow do workshop de automação e agentes de IA com **n8n** para estudantes de Engenharia Química.
Um **agente de Telegram** que recebe o nome de uma substância e as condições de operação (temperatura e pressão) e responde com um **Parecer Técnico de Pré-Dimensionamento e Segurança**.

> **Problema real:** ao introduzir um novo solvente/reagente em um processo, o engenheiro precisa consultar manualmente fichas de segurança (FISPQ/MSDS), buscar propriedades físico-químicas (massa molar, ponto de ebulição, densidade, riscos GHS) e avaliar compatibilidade com o equipamento. O agente automatiza essa primeira triagem.

---

## Arquitetura do workflow

Espelha o slide `case_SEQ.png`: 4 nós principais + subnós de modelo e ferramentas.

```mermaid
flowchart LR
    A["Telegram<br>Gatilho de recebimento<br>da mensagem"] --> B["Tratar Mensagem<br>(nó de tratamento<br>do input)"]
    B --> C["Agente de<br>Pré-Dimensionamento<br>(nó agêntico)"]
    C --> D["Enviar Parecer<br>(nó de envio<br>da mensagem)"]
    G["Modelo LLM<br>Groq"] -.-> C
    S["Tool: Buscar FISPQ<br>e dados de seguranca<br>(SerpAPI)"] -.-> C
    P["Tool: Consultar<br>propriedades no<br>PubChem"] -.-> C
```

| Nó | Tipo | Papel |
|---|---|---|
| **Receber Mensagem no Telegram** | Telegram Trigger | Dispara o workflow a cada mensagem enviada ao bot. |
| **Tratar Mensagem** | Set (Edit Fields) | Extrai `chat_id` (para responder na conversa certa), o texto e o nome do usuário. Sem código. |
| **Agente de Pré-Dimensionamento** | AI Agent | Recebe a mensagem, decide quais ferramentas chamar, consolida os dados e escreve o parecer. |
| **Enviar Parecer no Telegram** | Telegram | Devolve o parecer no mesmo chat de origem, em texto puro. |

## Como o agente decide

O modelo LLM recebe a mensagem do usuário junto com um **system prompt** que define sua persona (engenheiro químico sênior) e o formato obrigatório do parecer. Ele escolhe as ferramentas **pelo nome e pela descrição** de cada uma:

| Ferramenta | O que faz | Quando o agente usa |
|---|---|---|
| **Consultar propriedades no PubChem** | Consulta a base pública do PubChem (API PUG-REST, **sem chave**) e retorna fórmula, massa molar, nome IUPAC, SMILES, logP etc. | Sempre, para identificar a substância e confirmar dados moleculares. |
| **Buscar FISPQ e dados de seguranca** | Busca no Google via SerpAPI. | Para localizar FISPQ/MSDS e complementar ponto de ebulição, densidade, classificação GHS, incompatibilidades e EPIs. |

Sequência típica de uma execução:

```mermaid
sequenceDiagram
    participant U as Usuário (Telegram)
    participant W as Workflow (n8n)
    participant L as LLM (Groq)
    participant PC as PubChem
    participant SA as SerpAPI/Google
    U->>W: "acetona, 25 °C, 1 atm"
    W->>L: mensagem tratada + system prompt
    L->>PC: propriedades de "acetone"
    PC-->>L: fórmula, massa molar, IUPAC, logP
    L->>SA: "FISPQ acetona pdf" / "acetone MSDS GHS"
    SA-->>L: links e trechos de fichas de segurança
    L-->>W: parecer técnico (texto puro, máx. 3500 caracteres)
    W-->>U: Parecer Técnico de Pré-Dimensionamento e Segurança
```

## Formato da resposta

O parecer segue sempre a mesma estrutura (definida no system prompt):

1. **Identificação e propriedades** — massa molar, IUPAC, ponto de ebulição, densidade, logP (com fonte)
2. **Perigos e segurança (GHS)** — classes de perigo, frases H, EPIs, armazenamento
3. **Avaliação nas condições de operação** — estado físico na T/P informadas, proximidade do ponto de ebulição, riscos
4. **Compatibilidade e pré-dimensionamento** — materiais de construção e vedações, recomendações preliminares
5. **Observações e limitações** — o parecer é preliminar e não substitui FISPQ completa, HAZOP ou normas (NR-13, NR-20)

## Pré-requisitos (credenciais)

| Serviço | Como obter | Custo |
|---|---|---|
| **Telegram** | Fale com o `@BotFather` no Telegram → `/newbot` → copie o token | Grátis |
| **Groq** | Crie conta em `console.groq.com` → *API Keys* | Grátis |
| **SerpAPI** | Crie conta em `serpapi.com` → copie a API key | Grátis (~100 buscas/mês) |
| **PubChem** | — | **Não precisa de chave** |

## Como importar e rodar

1. No n8n, clique em **⋮ → Import from File** e selecione `Case SEQ UNICAMP — Agente de Pré-Dimensionamento e Segurança.json`.
2. Abra cada nó marcado e **vincule as 3 credenciais** (Telegram, Groq, SerpAPI).
3. Clique em **Active** para ativar o workflow (o webhook do Telegram é registrado automaticamente).
4. No Telegram, envie ao seu bot: `acetona, 25 °C, 1 atm`
5. Abra a aba **Executions** no n8n para ver as chamadas de ferramenta do agente em tempo real.

**Outras mensagens de teste:** `etanol, 60 °C, 1 atm` · `tolueno, 80 °C, 2 bar` · `ácido sulfúrico, 25 °C, 1 atm`

## Decisões de projeto (por que é assim?)

- **Nomes das ferramentas sem acento** (`Buscar FISPQ e dados de seguranca`): o nome do nó vira o nome da *tool* para o LLM, e Groq/LangChain rejeitam acentos e caracteres especiais.
- **Sem memória**: cada mensagem é autossuficiente (substância + T/P), mantendo a arquitetura de 4 nós do slide.
- **Limite de 3500 caracteres** no parecer: o Telegram corta mensagens acima de 4096.
- **URL do PubChem com propriedades fixas**: o modelo só preenche o nome da substância — a chamada é determinística e não depende do LLM escrever URLs.
- **`chatId` lido do nó "Tratar Mensagem"**: o nó de agente substitui o contexto do item, então a resposta precisa buscar o destinatário lá atrás.

## Aviso

Material didático. O parecer gerado é **preliminar** e não substitui a FISPQ completa do fornecedor, análise de riscos formal (HAZOP, What-If) nem as normas regulamentadoras aplicáveis.
