# Agente de Cotacao - Grupos WhatsApp (OTC)

Workflow n8n que monitora grupos de WhatsApp em tempo real, coleta mensagens e utiliza IA (Groq) para identificar e catalogar operacoes financeiras de balcao (OTC).

---

## Arquitetura Geral

O sistema opera em dois pipelines independentes:

```
COLETOR (tempo real)
  Webhook → Extrai Dados → Salva no Postgres

PROCESSADOR (a cada 10 min)
  Le Mensagens → Formata Lote → IA Analisa → Processa Resultado → Tem Operacoes? → Salva Planilha → Apaga Processadas
```

> **Nota:** O bot e 100% silencioso — nunca responde nos grupos.

---

## Pipeline Coletor (Tempo Real)

### 1. Webhook

- **Tipo:** HTTP POST
- **Funcao:** Ponto de entrada que recebe mensagens do servico WhatsApp (uazapi)
- **Path:** `fda23250-147f-4915-9e58-d2712fd7df0b`
- **Configuracao:** Registrar este path no webhook da uazapi (apenas grupos)

### 2. Extrai Dados

- **Funcao:** Parseia o payload do webhook e mapeia os campos em variaveis estruturadas
- **Campos extraidos:**
  - `grupoId` — ID do grupo (`message.chatid`)
  - `grupoNome` — Nome do grupo (`message.groupName`)
  - `remetente` — Nome do remetente (`message.senderName`)
  - `remetenteTelefone` — Telefone do remetente (`message.sender`)
  - `mensagem` — Texto da mensagem (`message.text`)
  - `dataHora` — Timestamp convertido para fuso `America/Sao_Paulo`
  - `messageId` — ID unico da mensagem
  - `fromMe` — Flag indicando se e mensagem propria (capturada mas nao filtrada neste pipeline)

### 3. Salva Postgres

- **Funcao:** Persiste a mensagem na tabela `mensagens_grupo` do Supabase
- **Colunas salvas:** `grupo_id`, `grupo_nome`, `remetente`, `remetente_telefone`, `mensagem`, `data_hora`, `message_id`
- **Tratamento de erro:** Continua em caso de duplicata (`message_id` UNIQUE)
- **Observacao:** Todas as mensagens sao salvas, incluindo as do proprio bot (`fromMe=true`)

---

## Pipeline Processador (A Cada 10 Minutos)

### 4. A Cada 10 Min (Schedule Trigger)

- **Funcao:** Gatilho agendado que dispara o processamento em lote a cada 10 minutos

### 5. Le Mensagens

- **Funcao:** Busca mensagens nao processadas no banco de dados
- **Query:** `SELECT * FROM mensagens_grupo ORDER BY grupo_id, data_hora ASC LIMIT 500`
- **Limite:** Ate 500 mensagens por ciclo

### 6. Formata Lote

- **Funcao:** Transforma os registros brutos em um bloco de texto formatado para a IA analisar
- **Agrupamento:** Mensagens agrupadas por `grupo_id`, ordenadas cronologicamente
- **Formato de saida:**
  ```
  === GRUPO: [nome_do_grupo] ===
  [timestamp] remetente: "texto da mensagem"
  ```
- **Variaveis geradas:**
  - `_loteTexto` — Bloco de texto formatado para o prompt da IA
  - `_maxId` — Maior ID do lote (usado para deletar mensagens apos processamento)
  - `_totalMensagens` — Total de mensagens no lote

### 7. AI Analisa Lote

- **Funcao:** Nucleo de inteligencia do sistema. Envia o lote formatado para o modelo Groq analisar
- **Modelo:** `openai/gpt-oss-120b` via **Groq** (`lmChatGroq`)
- **Papel:** Analista financeiro especializado em operacoes de balcao (OTC)
- **Regras de analise:**
  1. Identifica APENAS operacoes concretas com ativo E (quantidade OU preco)
  2. Ignora saudacoes, perguntas genericas, conversa casual
  3. Reconhece sinais de operacao:
     - **VENDA:** "Tenho", "Oferto", "Disponivel"
     - **COMPRA:** "Preciso", "Busco", "Compro", "Quero"
     - **FECHADA:** "Fechado", "Done", "Deal" → adiciona "OPERACAO FECHADA" nas observacoes
  4. Classes de ativos suportados:
     - Cambio (USD, EUR, GBP, CHF, JPY)
     - Renda Fixa (CDB, LCI, LCA, CRI, CRA, Debentures, Titulos Publicos)
     - Fundos de Investimento (cotas)
     - Criptomoedas (BTC, ETH, USDT)
     - Acoes e Derivativos (opcoes, futuros, NDF)
  5. Preserva valores exatos como escritos na mensagem
  6. Usa contexto completo da conversa para dados faltantes
  7. Trata confirmacoes — extrai dados completos de mensagens anteriores
- **Formato de saida:** JSON com array `operacoes`, cada item contendo:
  - `grupo`, `tipo`, `ativo`, `quantidade`, `preco`, `remetente`, `data_hora`, `observacoes`
- **Campo preco:** Nunca vazio — se nao mencionado, usa `"nao informado"`

### 8. Processa Resultado

- **Funcao:** Parseia a resposta JSON da IA e gera um item por operacao encontrada
- **Tratamento de erros:** Em caso de falha no parse, retorna `_semOperacao: true` com array vazio
- **Variaveis de saida:**
  - `_semOperacao` — Flag booleana (true = nenhuma operacao encontrada)
  - `_maxId` — Para controle de delecao posterior
  - Campos da operacao: `grupo`, `tipo`, `ativo`, `quantidade`, `preco`, `remetente`, `dataHora`, `observacoes`

### 9. Tem Operacoes?

- **Funcao:** Branch condicional que verifica se alguma operacao foi encontrada
- **Logica:** `_semOperacao === false`
- **Rota verdadeira (true):** Salva na planilha → deleta mensagens
- **Rota falsa (false):** Pula direto para deletar mensagens (sem salvar nada)

### 10. Salva Planilha

- **Funcao:** Registra as operacoes identificadas no Google Sheets
- **Aba:** `Operacoes`
- **Modo:** Append (adiciona novas linhas)
- **Colunas mapeadas:**

  | Coluna na Planilha | Campo de origem |
  |---|---|
  | Data/hora | `dataHora` (formatado como `dd/MM/yyyy HH:mm`) |
  | Remetente | `remetente` |
  | Grupo | `grupo` |
  | Tipo | `tipo` (COMPRA ou VENDA) |
  | Ativo | `ativo` |
  | Observacoes | `observacoes` |
  | Preco (U$) | `quantidade` ⚠️ |

  > **Atencao:** A coluna `Preco (U$)` esta atualmente recebendo o campo `quantidade`. O campo `preco` extraido pela IA nao e salvo na planilha. Verificar se isso e intencional ou um bug de mapeamento.

- **Configuracao necessaria:** Trocar o ID da planilha no node pelo ID do seu Google Sheets

### 11. Apaga Processadas

- **Funcao:** Remove as mensagens ja processadas do banco de dados
- **Query:** `DELETE FROM mensagens_grupo WHERE id <= [_maxId]`
- **Objetivo:** Evitar reprocessamento e manter o banco limpo

---

## Banco de Dados (Supabase PostgreSQL)

### Tabela: `mensagens_grupo`

| Coluna | Tipo | Descricao |
|---|---|---|
| id | BIGSERIAL PK | ID auto-incremento |
| grupo_id | TEXT NOT NULL | Identificador do grupo WhatsApp |
| grupo_nome | TEXT | Nome de exibicao do grupo |
| remetente | TEXT | Nome do remetente |
| remetente_telefone | TEXT | Telefone do remetente |
| mensagem | TEXT NOT NULL | Conteudo da mensagem |
| data_hora | TIMESTAMP WITH TIME ZONE | Timestamp (fuso Sao Paulo) |
| message_id | TEXT UNIQUE NOT NULL | ID unico da mensagem (evita duplicatas) |
| criado_em | TIMESTAMP WITH TIME ZONE | Timestamp de criacao do registro |

### Indices

- `idx_msg_grupo_id` — Otimiza consultas por grupo
- `idx_msg_data_hora` — Otimiza consultas por periodo
- `idx_msg_criado_em` — Otimiza consultas de arquivamento

---

## Configuracao Inicial

1. **Postgres (Supabase):** Configurar a credencial nos nodes `Salva Postgres`, `Le Mensagens` e `Apaga Processadas`
2. **Groq:** Configurar a credencial no node `Groq Chat Model`
3. **Google Sheets:** Configurar OAuth2 e trocar o ID da planilha no node `Salva Planilha`
4. **uazapi (WhatsApp):** Registrar a URL do webhook (apenas grupos) com o path do node `Webhook`

---

## Credenciais Necessarias

| Servico | Usado em | Funcao |
|---|---|---|
| **Supabase PostgreSQL** | Salva Postgres, Le Mensagens, Apaga Processadas | Armazenamento temporario de mensagens |
| **Groq API** | AI Analisa Lote (via Groq Chat Model) | LLM para extracao de operacoes OTC |
| **Google Sheets OAuth2** | Salva Planilha | Registro de operacoes na planilha |
| **uazapi (WhatsApp)** | Webhook | Integracao com grupos WhatsApp |

---

## Caracteristicas

- **Operacao silenciosa** — O bot nunca responde nos grupos
- **Processamento em lote** — Intervalos de 10 minutos (configuravel no Schedule Trigger)
- **Escalavel** — Ate 500 mensagens por ciclo de processamento
- **Fuso horario** — Todos os timestamps em `America/Sao_Paulo`
- **Tolerante a erros** — Continua em caso de mensagens duplicadas (message_id UNIQUE)
- **Preserva dados** — Valores extraidos exatamente como escritos nas mensagens
- **Contexto completo** — IA usa historico da conversa para completar dados faltantes
- **Limpeza automatica** — Mensagens processadas sao deletadas do Postgres apos cada ciclo
