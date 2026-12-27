# Assistente Financeiro com MCP — Banco Teste

Projeto do **Bootcamp Bradesco — Agentes de IA do Zero à Prática (DIO)**: um web app em formato de **chat** que responde, em português, sobre contas, saldos e transações de um banco de teste. O caminho de cada resposta segue o padrão **MCP (Model Context Protocol)**: a IA se conecta a servidores MCP para buscar o contexto — a **Pluggy** explica a integração brasileira pela documentação oficial, e a **Plaid** fornece o modelo de dados bancários (contas, saldos e transações) em ambiente sandbox.

**App publicado:** https://assistente-financeiro-bab.pages.dev/

## Onde o cliente já está — e o que o assistente responde

O cliente já está **na conversa** — é assim que ele fala com o banco no dia a dia (chat no app/site, no estilo WhatsApp). Em vez de navegar por menus, ele pergunta em linguagem simples e o assistente responde com o dado organizado, incluindo tabelas:

- **"Qual é o meu saldo?"** → saldos de todas as contas, o total disponível e o aviso de que o saldo do cartão é a fatura (dívida);
- **"Minhas transações recentes"** → extrato com entradas (+) e saídas (−);
- **"Gastos por categoria"** → tabela com total e % por categoria;
- **"Quais são meus padrões de gasto?"** → três padrões calculados das transações: maior categoria, gastos recorrentes (assinaturas) e maior gasto único;
- **"Quanto devo no cartão?"** → fatura em aberto, com a explicação de por que o saldo do cartão é dívida, e as compras do período;
- **"Quanto gastei com alimentação?"** → total e detalhamento de qualquer categoria.

**Melhoria escolhida** (das ideias para evoluir): **valores também em reais**, com a conversão declarada no app e neste README — câmbio fixo de demonstração de **US$ 1 = R$ 5,40** — além de perguntas por categoria, período e conta.

## De onde vem cada dado

| Dado | Fonte | Como chega ao chat |
|---|---|---|
| Conceitos da integração brasileira (Item, conectores, Open Finance) | **Pluggy**, via servidor MCP oficial de documentação | Consulta em linguagem natural à ferramenta `query` do MCP, com fontes citadas |
| Contas, saldos e transações (formato dos dados) | **Plaid (sandbox)** — modelo de dados | Nesta **Etapa 1**, os dados fictícios ficam locais no app, espelhando o formato da Plaid (ver abaixo) |
| Respostas em linguagem simples | O próprio app | Regras de interpretação da pergunta + formatação em tabelas |

**Consulta real feita à Pluggy via MCP neste projeto** — pergunta: *"O que é um Item na Pluggy?"* Resposta (resumo): um **Item** é a referência que guarda os parâmetros e as credenciais (criptografadas) do usuário para coletar dados de uma instituição financeira; ele é criado pelo **Pluggy Connect Widget** (recomendado) ou via API, habilita os produtos financeiros escolhidos e mantém os dados sincronizados automaticamente, cobrindo até os últimos 365 dias. Fontes retornadas pelo MCP: *Item* (`/pt/docs/connections/item`), *Criando um Item* (`/pt/docs/open-finance/creating-item`) e *Introdução ao Connect Widget* (`/pt/docs/connect-widget/introduction`).

> ⚠️ A Plaid é um **laboratório**: não representa o Open Finance brasileiro, que em produção exige consentimento e segurança (na Pluggy, isso é o fluxo do Item com o Connect Widget). O app avisa na tela que **os dados são fictícios**.

## Como configurar os servidores MCP

### Pluggy (Streamable HTTP, sem chave)

Nas configurações de MCP da sua IA (Codex ou outra), adicione um servidor **Streamable HTTP**:

- **URL:** `https://mcp.pluggy.ai/mcp`
- **Chave:** nenhuma

Confira com o comando `/mcp` e peça à IA: *"O que é um Item?"* — a resposta vem da documentação, com as fontes.

### Plaid (STDIO, com chaves de sandbox)

1. Crie uma conta gratuita na Plaid e copie o **Client ID** e o **secret de Sandbox** em **Developers → Keys**;
2. Instale o **uv** (gerenciador que fornece o `uvx`);
3. Adicione o servidor **`mcp-server-plaid`**, do tipo **STDIO**, com o caminho do `uvx` no comando e as duas chaves como variáveis de ambiente:

```json
{
  "mcpServers": {
    "plaid": {
      "command": "/caminho/para/uvx",
      "args": ["mcp-server-plaid"],
      "env": {
        "PLAID_CLIENT_ID": "SEU_CLIENT_ID",
        "PLAID_SECRET": "SEU_SECRET_SANDBOX"
      }
    }
  }
}
```

Com o servidor ativo, cria-se um **Item de teste** e leem-se contas, saldos e transações. **Convenção da Plaid: valor positivo é saída** (gasto); valor negativo é entrada. É essa convenção que os dados locais deste app seguem.

> 🔐 Nenhuma chave real está neste repositório: os valores acima são exemplos. Na **Etapa 2**, as chaves ficam só no servidor (backend), nunca no app publicado.

## A especificação usada para construir o chat

O chat foi construído a partir desta especificação (equivalente às páginas 25–28 do guia do desafio), com nome e cenário próprios:

> Crie um web app de chat chamado "Assistente do Banco Teste", em português, para um banco de teste (dados fictícios, com aviso visível de ambiente de demonstração). O assistente responde sobre: saldos de contas (corrente, poupança e cartão), transações recentes, gastos por categoria, três padrões de gasto calculados das transações, fatura do cartão (explicando que o saldo do cartão é dívida) e total gasto por categoria perguntada. As respostas devem usar linguagem simples e tabelas quando houver lista de valores. Mostrar os valores em dólar e em reais, com a conversão declarada (US$ 1 = R$ 5,40, câmbio fixo de demonstração). Seguir a convenção da Plaid: valor positivo = saída. Incluir sugestões de perguntas tocáveis acima do campo de texto. Etapa 1: dados fictícios locais, no formato Plaid sandbox, sem chaves no cliente.

**Ajustes depois da primeira versão:** (1) correção da busca por categoria, que falhava por diferença de maiúsculas/acentos na comparação ("alimentação" × "Alimentação"); (2) explicação fixa, na resposta de saldo, de que o saldo do cartão é a fatura em aberto; (3) aviso de dados fictícios fixo no topo do app, como pede o desafio.

## Estrutura do repositório

- `index.html` — o web app completo (chat, dados fictícios locais e regras de resposta), publicado como site estático;
- `README.md` — este documento.

## Tecnologias

HTML · CSS · JavaScript (sem dependências) · MCP (Pluggy via Streamable HTTP; Plaid via STDIO) · Publicação em site estático gratuito
