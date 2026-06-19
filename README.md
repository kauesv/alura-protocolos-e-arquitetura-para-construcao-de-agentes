# Protocolos e Arquitetura para Construcao de Agentes

Repositorio de estudos praticos baseado no curso da Alura sobre protocolos e arquitetura para construcao de agentes, expandido com implementacoes e adaptacoes proprias.

Os principais casos de estudo trabalhados no curso e aplicados neste repositorio sao:

- roteamento de intencao com LLM
- orquestracao multiagente
- descoberta semantica de capacidades
- exposicao de tools e resources via MCP
- integracao de UI com streaming de eventos
- separacao entre camada de orquestracao, especialistas e backend de suporte

Com isso, o projeto explora quatro frentes complementares:

- `A2A` para comunicacao entre agentes especializados
- `MCP` para exposicao de ferramentas e recursos ao ecossistema de agentes
- `AG-UI` para streaming e integracao com interfaces
- `BFA` para descoberta e resolucao de capacidades em uma camada dedicada

O cenario modela um banco ficticio, `MDBank`, com um supervisor central, agentes especialistas em produtos bancarios, um servidor MCP com recursos do dominio e duas interfaces de usuario.

---

## Visao Geral

O projeto demonstra como combinar protocolos e padroes modernos de agentes em uma arquitetura distribuida:

- um `supervisor` recebe a solicitacao do usuario, classifica a intencao e orquestra a resposta
- agentes A2A especializados tratam fluxos de `abertura de conta` e `cartao de credito`
- o servico `recursos` expoe dados e ferramentas via `FastMCP`
- o `bfa` indexa agentes e ferramentas para descoberta semantica
- um frontend `Streamlit` consome o endpoint simples de chat
- um frontend `React` consome eventos no padrao `AG-UI`

---

### Papel de cada componente

- `supervisor/`: API FastAPI que roteia a intencao do usuario e entrega respostas simples ou stream de eventos AG-UI.
- `agents/abrir_conta/`: agente A2A responsavel por onboarding e criacao de conta.
- `agents/cartao_credito/`: agente A2A responsavel por duvidas e solicitacoes de cartao.
- `recursos/`: servidor MCP com recursos, prompts e ferramentas do dominio bancario.
- `bfa/`: backend para descoberta unificada de agentes e tools, com resolucao por similaridade.
- `frontend/`: interface Streamlit para conversar com o supervisor pelo endpoint `/chat`.
- `frontend_ag_ui/`: interface React que consome eventos do protocolo AG-UI.

---

## Servicos e Portas

| Servico | Porta | Funcao |
|---|---:|---|
| `supervisor` | `8080` | Orquestracao central e endpoint AG-UI |
| `frontend` | `9090` | Chat Streamlit |
| `abrir_conta_agent` | `8081` | Agente A2A de abertura de conta |
| `cartao_credito_agent` | `8082` | Agente A2A de cartao |
| `bfa` | `8083` | Descoberta e resolucao de capacidades |
| `recursos` | `8084` | Servidor MCP com recursos e tools |
| `frontend-ag-ui` | `3000` | Interface React para eventos AG-UI |

---

## Configuracao do Ambiente

### 1. Pre-requisitos

- Docker e Docker Compose
- Node.js 18+ se quiser rodar o frontend React fora do container
- Python 3.13 se quiser rodar servicos manualmente
- chave `OPENAI_API_KEY`

### 2. Variaveis de ambiente

O servico `supervisor` depende de um arquivo:

```env
supervisor/.env
```

Com pelo menos:

```env
OPENAI_API_KEY=""
```

Os agentes especializados tambem possuem `.env.example`, caso voce queira evoluir os fluxos locais de forma independente.

---

## Como Executar com Docker Compose

Suba toda a stack:

```bash
docker compose up --build
```

Depois acesse:

- Streamlit: `http://localhost:9090`
- React AG-UI: `http://localhost:3000`
- Supervisor API: `http://localhost:8080`
- BFA: `http://localhost:8083`
- Recursos MCP: `http://localhost:8084`

Para encerrar:

```bash
docker compose down
```
---

## Testes

### Cenário: Abertura de Conta

1. Inicie o fluxo:

    CLIQUE EM:
   ```text
   Quero abrir uma conta
   ```

2. Informe os dados do cliente:

    ENVIE:
   ```text
   Meu nome é Levina Passos e meu CPF é 38888206850
   ```

### Cenário: Solicitação de Cartão
1. Solicite um cartão de crédito:

    ENVIE:
   ```text
   Quero um cartão de crédito, meu CPF é 38888206850
   ```

2. Consulte os detalhes do cartão emitido:

    ENVIE:
   ```text
   meu cpf é 388.882.068-50 me de os detalhes do cartao
   ```

---

## Como Funciona o Fluxo

### 1. Supervisor

O `supervisor` recebe a mensagem do usuario e usa um modelo OpenAI para decidir quais agentes devem responder. O roteamento considera o contexto do dominio `MDBank` e pode acionar mais de um agente quando necessario.

### 2. Agentes A2A

Os agentes em `agents/` expõem `Agent Cards` e rotas `JSON-RPC` via `a2a-sdk`. Cada um define:

- identidade do agente
- habilidades (`skills`)
- exemplos de uso
- executor responsavel pela logica

### 3. Recursos MCP

O servico `recursos` oferece:

- `resources` para consultar conta e cartao por CPF
- `tools` para criar conta, consultar dados e solicitar cartao
- `prompts` reutilizaveis para fluxos de onboarding

Os dados persistem em `recursos/db.json`.

### 4. BFA

O `bfa` descobre agentes A2A e tools MCP, consolida tudo em um registro unico e permite resolver capacidades por texto, com endpoints especificos para agentes ou tools.

### 5. Frontends

- o `frontend` Streamlit usa um fluxo de chat simples via `POST /chat`
- o `frontend_ag_ui` consome streaming de eventos no endpoint raiz do `supervisor`, adequado para experiencias mais ricas de agentes

---

## Endpoints Principais

### Supervisor

- `POST /chat`: resposta direta em JSON
- `POST /`: execucao com streaming de eventos `AG-UI`

### BFA

- `GET /skills`
- `GET /skills/agents`
- `GET /skills/tools`
- `GET /resolve?query=...`
- `GET /resolve/agents?query=...`
- `GET /resolve/tools?query=...`

### Recursos MCP

- `GET /tools`
- resources `conta://{cpf}`
- resources `cartao://{cpf}`

---

## Contato

Para mais informações ou para discutir qualquer um dos repositórios, sinta-se à vontade para entrar em contato:

- **Email:** [kauesousavieira534@gmail.com](mailto:kauesousavieira534@gmail.com)
- **LinkedIn:** [LinkedIn](https://www.linkedin.com/in/kaue-sousa-vieira/)

---
Obrigado por visitar meu repositório!
