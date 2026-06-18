# Guia de Implantação - Carcará Sentinela

Este guia instrui o passo a passo para configurar, construir e executar o ecossistema do **Carcará Sentinela** (Backend, Frontend e Banco de Dados) utilizando contêineres Docker. O projeto está estruturado para rodar tanto em ambiente de desenvolvimento local quanto em simulação de produção.

---

## Pré-requisitos

Antes de iniciar, certifique-se de ter instalado em sua máquina:
* **Docker** e **Docker Compose**
* Uma conta no **Google Cloud Console** (para o funcionamento do login/cadastro via OAuth 2.0)

---

## 1. Configuração das Variáveis de Ambiente (`.env`)

O ecossistema necessita de dois arquivos `.env` distintos para funcionar corretamente. Você deve criá-los manualmente nas raízes de suas respectivas pastas.

### Backend (`/api/.env`)
Crie o arquivo `.env` dentro do diretório `/api` e configure as seguintes chaves:

```env
# Porta onde a API Express irá rodar internamente
PORT=3000

# URL de Conexão do MongoDB (Ajustada dinamicamente pelo Docker Compose)
MONGO_URI=mongodb://banco_dados:27017/carcara_db_dev

# Chave secreta para assinatura e validação dos Tokens JWT do sistema
JWT_SECRET=sua_chave_secreta_super_segura_aqui

# Credenciais do Google OAuth 2.0 (Obtidas no Google Cloud Console)
GOOGLE_CLIENT_ID=seu_client_id_do_google_aqui.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=sua_chave_secreta_do_google_aqui
```

### Frontend (`/app/.env` ou `/app/.env.local`)
Crie o arquivo `.env` dentro do diretório `/app`. Por segurança e padrão do Vite, apenas variáveis iniciadas com o prefixo VITE_ são expostas ao código do navegador:

```env
# Client ID do Google para o SDK do Frontend (Deve ser idêntico ao do backend)
VITE_GOOGLE_CLIENT_ID=seu_client_id_do_google_aqui.apps.googleusercontent.com
```

> Nota Importante sobre o Google OAuth: No painel do Google Cloud Console, lembre-se de autorizar as URIs de origens JavaScript (`http://localhost:5173` e `http://localhost`) conforme o ambiente que for rodar.

## 2. Executando o Sistema via Docker Compose

O projeto possui dois arquivos de configuração do Docker para cenários diferentes. Escolha um dos fluxos abaixo de acordo com a sua necessidade.

### Opção A: Ambiente de Desenvolvimento (Recomendado)

Ideal para o desenvolvimento ativo de novas funcionalidades. Este modo utiliza bind mounts para espelhar o código da sua máquina para dentro do contêiner e ativa o Hot Reloading (atualização automática ao salvar arquivos).  

Para rodar, utilize o arquivo `docker-compose.dev.yml`:
```bash
docker-compose -f docker-compose.dev.yml up --build
```
- Frontend (Vue 3 / Vite): Disponível em `http://localhost:5173`
- Backend (Node.js API): Disponível em `http://localhost:3000`
- Banco de Dados (MongoDB): Alocado na base `carcara_db_dev`

### Opção B: Ambiente de Produção / Homologação

Ideal para validar o comportamento final do sistema, simular o desempenho de rede ou apresentar a defesa do projeto. Este modo realiza o build estático da aplicação e expõe o frontend na porta padrão da web.

Para rodar, utilize o arquivo `docker-compose.yml`:

```bash
docker-compose -f docker-compose.yml up --build
```

- Frontend (Empacotado / Produção): Disponível em `http://localhost` (Porta 80)

- Backend (Node.js API): Disponível em `http://localhost:3000`

- Banco de Dados (MongoDB): Alocado na base oficial `carcara_db`

## 3. Estrutura de Comunicação e Portas
A tabela abaixo resume a topologia da aplicação quando inicializada:

| Serviço | Porta Exposta | Descrição | Volume Atrelado | 
| - | - | - | - |
| banco_dados | `27017` | Banco de dados NoSQL MongoDB | Persistência física de dados em volume nomeado |
| api | `3000` | Backend Express / TypeScript | Sincronização do código local `/api` |
| app (Dev) | `5173` | Frontend com Dev Server do Vite | Sincronização e Polling HMR `/app` |
| app (Prod) | `80` | Frontend estático servido em produção | Sem volume local (Código embutido no Build) |

## Resolução de Problemas Comuns

* O login do Google fecha imediatamente ou dá erro de Origem: Verifique se a URL atual do seu navegador (com ou sem a porta `:5173`) está rigorosamente igual à cadastrada na lista de "Origens JavaScript autorizadas" dentro do console de desenvolvedor do Google.

* OErros de CORS no ambiente local: O arquivo de configuração do Vite (`vite.config.ts`) está programado com um Proxy reverso mapeando requisições locais de `/api` para a porta 3000 do contêiner da API, evitando barramentos do navegador.

* OO código do Frontend não atualiza no Docker (Dev): O ambiente de desenvolvimento utiliza a variável `CHOKIDAR_USEPOLLING=true` para forçar o Vite a escutar as alterações feitas pelo seu editor de código através do WSL/Linux/Windows. Certifique-se de não remover essa flag.