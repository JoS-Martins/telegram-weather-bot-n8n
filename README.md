# Chatbot de Clima no Telegram com N8N

Chatbot no Telegram, feito com **N8N**, que informa a **temperatura atual de qualquer cidade do Brasil** usando a API gratuita da **OpenWeather**.

O usuário envia o nome da cidade (ex.: `Belo Horizonte,MG,BR`) e o bot responde:

```
🌤️ A temperatura em Belo Horizonte é de 25°C.
```

Se a cidade não existir ou a resposta da API for inválida:

```
❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
```

### Bot funcionando

![Conversa com o bot no Telegram](docs/bot-funcionando.jpg)

> Qualquer texto que não seja uma cidade válida (inclusive o `/start`) recebe a mensagem de erro acima.

---

##  Arquivos do repositório

| Arquivo | Descrição |
|---|---|
| `workflow-chatbot-telegram.json` | Workflow exportado do N8N (arquivo principal da entrega) |
| `README.md` | Esta documentação |
| `docs/bot-funcionando.jpg` | Print do bot respondendo no Telegram |
| `docker-compose.yml` | Opcional: sobe o N8N localmente com Docker |
| `.env.example` | Modelo das variáveis de ambiente (sem valores reais) |
| `.gitignore` | Impede que o `.env` com segredos seja enviado ao GitHub |

> **Nenhum token ou chave real está no repositório.** O workflow lê a chave da OpenWeather pela expressão `{{ $env.OPENWEATHER_API_KEY }}` e o token do Telegram fica salvo apenas nas credenciais do N8N.

---

## 🔄 Como o workflow funciona

```
Telegram Trigger
      │
      ▼
Capturar e formatar entrada (Set)  →  cria a variável queue
      │
      ▼
OpenWeather - Clima atual (HTTP Request)
      │
      ▼
Resposta válida? (IF)
   │ verdadeiro                         │ falso
   ▼                                    ▼
Mensagem determinística (fallback)   Enviar mensagem de erro (Telegram)
   │
   ▼
Google Gemini (opcional, desativado)
   │
   ▼
Definir mensagem final (Code)
   │
   ▼
Enviar temperatura (Telegram)
```

| Nó | Função |
|---|---|
| **Telegram Trigger** | Inicia o workflow ao receber uma mensagem de texto (`updates: message`). |
| **Capturar e formatar entrada** (Set) | Guarda o texto na variável `queue`: remove espaços extras, retira acentos, converte para minúsculas e monta no padrão da OpenWeather (`cidade,br`). Também guarda `uf`, `mensagem_original` e `chat_id`. |
| **OpenWeather - Clima atual** (HTTP Request) | `GET https://api.openweathermap.org/data/2.5/weather` com **Send Query Parameters** ativado: `q`/`queue` (cidade formatada), `units=metric` (°C), `lang=pt_br`, `appid={{ $env.OPENWEATHER_API_KEY }}`. Configurado com *Full Response* e *Never Error* para que o status HTTP possa ser checado no IF. |
| **Resposta válida?** (IF) | Verdadeiro se o status HTTP for `200` **e** existirem os campos `main.temp` e `name`. Caso contrário, segue para a mensagem de erro. |
| **Mensagem determinística (fallback)** (Code) | Extrai a temperatura, arredonda com `Math.round` e monta a frase final. |
| **Google Gemini (opcional)** | Reescreve a mensagem de forma mais natural. Vem **desativado** por padrão. |
| **Definir mensagem final** (Code) | Usa a resposta do Gemini se ela for válida (e contiver a temperatura correta). Senão, usa a mensagem do fallback. |
| **Enviar temperatura / Enviar mensagem de erro** (Telegram) | Respondem ao usuário no mesmo chat. |

### Formatos de entrada aceitos

Todos estes funcionam: `São Paulo,SP,BR`, `sao paulo`, `Belo Horizonte - MG`, `Vitória/ES`, `  Goiânia  `.

> **Sobre o parâmetro `queue`:** o enunciado chama a variável de `queue`, mas a API da OpenWeather lê a cidade no parâmetro **`q`**. Por isso o nó HTTP envia os dois com o mesmo valor: `q` (que a API usa de fato) e `queue` (para seguir o enunciado; a API ignora parâmetros extras). A OpenWeather só usa o código de estado para cidades dos EUA, então a UF é lida mas não é enviada; a busca é feita como `cidade,br`, sempre restrita ao Brasil.

---

## Pré-requisitos

- N8N 2.x (testado com a versão **2.49.9**, imagem `n8nio/n8n:latest`)
- Uma conta no Telegram e um bot criado no **@BotFather**
- Uma conta gratuita na **OpenWeather** com uma API Key
- **ngrok** (ou outro túnel HTTPS, como Cloudflare Tunnel): necessário para o Telegram alcançar o N8N rodando na sua máquina
- Docker e Docker Compose (recomendado) **ou** Node.js, para rodar com `npx n8n`

### Variáveis esperadas

| Variável | Onde é usada |
|---|---|
| `OPENWEATHER_API_KEY` | Variável de ambiente do N8N, lida no nó HTTP Request via `{{ $env.OPENWEATHER_API_KEY }}` |
| `TELEGRAM_BOT_TOKEN` | Token do bot, inserido na credencial **Telegram API** do N8N |
| `WEBHOOK_URL` | URL pública HTTPS do N8N (a do ngrok), terminando com `/` |

---

## Passo a passo

### 1. Obter as chaves

1. **Telegram:** no app, procure `@BotFather`, envie `/newbot`, escolha um nome e um usuário terminado em `bot`. Copie o token fornecido.
2. **OpenWeather:** crie a conta em <https://home.openweathermap.org/users/sign_up>, confirme o e-mail e copie sua chave em <https://home.openweathermap.org/api_keys>.
   > Chaves novas podem levar de alguns minutos até 2 horas para serem ativadas.

### 2. Instalar e iniciar o ngrok

O Telegram só envia mensagens para uma URL **HTTPS pública**, então é preciso expor a porta 5678 do N8N.

| Sistema | Instalação |
|---|---|
| **Windows** | `winget install ngrok.ngrok` |
| **macOS** | `brew install ngrok` |
| **Linux** | `sudo snap install ngrok` (ou baixe em <https://ngrok.com/download>) |

Crie uma conta gratuita em <https://dashboard.ngrok.com>, copie seu authtoken e rode (igual nos três sistemas):

```bash
ngrok config add-authtoken SEU_AUTHTOKEN
ngrok http 5678
```

Copie a URL `https://....ngrok-free.app` que aparece em *Forwarding*. Ela será o `WEBHOOK_URL` do próximo passo. **Deixe esse terminal aberto.**

### 3. Subir o N8N

**Opção A: com Docker (recomendado)**

```bash
git clone https://github.com/JoS-Martins/telegram-weather-bot-n8n.git
cd telegram-weather-bot-n8n
```

Crie o `.env` a partir do modelo:

| Sistema | Comando |
|---|---|
| **Windows (PowerShell)** | `copy .env.example .env` |
| **Linux / macOS** | `cp .env.example .env` |

Edite o `.env` com um editor de texto e preencha `OPENWEATHER_API_KEY`, `TELEGRAM_BOT_TOKEN` e `WEBHOOK_URL` (a URL do ngrok, **terminando com `/`**). Depois:

```bash
docker compose up -d
```

> No Windows, abra o **Docker Desktop** antes e espere aparecer "Engine running". A primeira execução baixa a imagem do N8N e pode demorar alguns minutos.

Acesse <http://localhost:5678>.

**Opção B: sem Docker (Node.js)**

| Sistema | Comandos |
|---|---|
| **Linux / macOS** | `export OPENWEATHER_API_KEY="sua_chave_aqui"`<br>`export N8N_BLOCK_ENV_ACCESS_IN_NODE=false`<br>`export WEBHOOK_URL="https://sua-url-publica/"`<br>`npx n8n` |
| **Windows (PowerShell)** | `$env:OPENWEATHER_API_KEY="sua_chave_aqui"`<br>`$env:N8N_BLOCK_ENV_ACCESS_IN_NODE="false"`<br>`$env:WEBHOOK_URL="https://sua-url-publica/"`<br>`npx n8n` |

> **Importante:** a variável `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` é necessária para que a expressão `$env.OPENWEATHER_API_KEY` funcione nas versões mais recentes do N8N. O `docker-compose.yml` já a define.

> No N8N Cloud o webhook público já vem pronto e o ngrok não é necessário.

### 4. Importar o workflow

1. No N8N, clique em **Workflows → Create Workflow** (ou **+**).
2. No menu **⋯** (canto superior direito), escolha **Import from File...**.
3. Selecione `workflow-chatbot-telegram.json`.

### 5. Configurar as credenciais

**Telegram (`TELEGRAM_BOT_TOKEN`)**

1. Abra o nó **Telegram Trigger**.
2. Em *Credential to connect with*, clique em **Create New Credential** (tipo *Telegram API*).
3. No campo **Access Token**, cole o token do BotFather (ou use a expressão `{{ $env.TELEGRAM_BOT_TOKEN }}` se a variável estiver no `.env`).
4. Salve e selecione essa mesma credencial nos nós **Enviar temperatura** e **Enviar mensagem de erro**.

**OpenWeather (`OPENWEATHER_API_KEY`)**

Não precisa criar credencial no N8N: o nó **OpenWeather - Clima atual** já usa `{{ $env.OPENWEATHER_API_KEY }}`. Basta a variável estar definida no ambiente do N8N (passo 3). Depois de alterar o `.env`, recrie o container: `docker compose up -d`.

### 6. Ativar e testar

1. Salve o workflow e ative o botão **Active** (canto superior direito).
2. No Telegram, abra o seu bot e envie mensagens de teste:

| Você envia | O bot responde (exemplo) |
|---|---|
| `Belo Horizonte,MG,BR` | 🌤️ A temperatura em Belo Horizonte é de 25°C. |
| `São Paulo,SP,BR` | 🌤️ A temperatura em São Paulo é de 22°C. |
| `vitoria - es` | 🌤️ A temperatura em Vitória é de 27°C. |
| `Cidadeinexistente,XX,BR` | ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR). |

> As temperaturas acima são apenas exemplos; o bot devolve o valor atual.

---

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| O bot não responde nada | Confira se o workflow está com **Active** ligado, se o `ngrok http 5678` continua rodando e olhe a aba **Executions** do N8N para ver em qual nó houve erro. |
| Erro ao ativar o workflow (webhook / HTTPS) | O `WEBHOOK_URL` precisa ser HTTPS, igual à URL atual do ngrok e terminar com `/`. |
| A URL do ngrok mudou (ngrok gratuito muda a cada reinício) | Atualize o `WEBHOOK_URL` no `.env`, rode `docker compose up -d` e **desative e reative** o workflow. |
| Bot responde sempre "Cidade não encontrada" | Chave da OpenWeather recém-criada ainda não ativada (pode levar até 2 h) ou `OPENWEATHER_API_KEY` não preenchida no `.env`. |
| `docker compose` não conecta ao Docker | No Windows/macOS, abra o Docker Desktop e aguarde o engine iniciar. No Linux, verifique `sudo systemctl status docker`. |
| Erro de acesso a `$env` no nó HTTP | Confirme `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` (já definido no `docker-compose.yml`). |

---

## 🤖 Opcional: Google Gemini

- **Onde está:** nó **Google Gemini (opcional)**, entre *Mensagem determinística (fallback)* e *Definir mensagem final*.
- **Configuração:** modelo `gemini-2.0-flash`, **temperatura 0.1** (respostas determinísticas), instruído a responder em português e no formato `{"message":"...","ok":true}`.
- **Estado padrão:** **desativado**. Assim o workflow funciona e pode ser avaliado sem custos e sem credenciais do Gemini.
- **Fallback obrigatório:** o nó Code **Mensagem determinística (fallback)** sempre gera a mesma mensagem de forma determinística. O nó **Definir mensagem final** só usa a resposta do Gemini se ela for válida e contiver a temperatura correta; em qualquer outro caso (nó desativado, sem credencial, erro ou resposta estranha), usa o fallback.

**Como ativar:**

1. Gere uma API Key em <https://aistudio.google.com/app/apikey>.
2. No N8N, abra o nó **Google Gemini (opcional)** e crie a credencial **Google Gemini (PaLM) API**, colando a chave no campo *API Key*.
3. Clique com o botão direito no nó e escolha **Activate** (ou use o atalho `D`).
4. Salve o workflow.

> Se a sua versão do N8N não tiver esse nó, apague-o e conecte o fallback direto em *Definir mensagem final*; o bot continua funcionando igual.

---

## Segurança

- O arquivo `.env` está no `.gitignore` e **não deve** ser enviado ao GitHub.
- O JSON do workflow não contém tokens, chaves nem IDs de credenciais.
- Para conferir antes de enviar (o comando não deve retornar nada):

| Sistema | Comando |
|---|---|
| **Linux / macOS** | `grep -nE "[0-9]{8,10}:[A-Za-z0-9_-]{35}\|[a-f0-9]{32}\|AIza" workflow-*.json` |
| **Windows (PowerShell)** | `Select-String -Path workflow-*.json -Pattern '[0-9]{8,10}:[A-Za-z0-9_-]{35}\|[a-f0-9]{32}\|AIza'` |

---

## ☑️ Checklist

- [x] Workflow inicia com Telegram Trigger
- [x] Texto capturado na variável `queue` (Set node), normalizado
- [x] HTTP Request para a OpenWeather com Send Query Parameters (`q`/`queue`, `units`, `lang`, `appid` via `$env`)
- [x] Temperatura extraída e arredondada
- [x] IF valida status HTTP e campos da resposta
- [x] Mensagem de sucesso e de erro enviadas pelo Telegram
- [x] Gemini opcional com fallback determinístico
- [x] Nenhuma credencial no repositório
