# NetStock

Sistema full-stack para gestão patrimonial, controle de inventário, manutenção e ciclo de vida de ativos de redes de computadores.

## Propósito

O NetStock organiza equipamentos como roteadores, switches, servidores e pontos de acesso em uma interface unificada, conectada a uma API RESTful com persistência em banco de dados e controle de acesso por autenticação JWT.

## Funcionalidades e Telas

- **Login e Gestão de Usuários (`login.html`):** autenticação com token JWT, cadastro de usuários, alteração de senha e controle de permissões.
- **Dashboard (`index.html`):** visão geral dos ativos, distribuição por categoria, indicadores operacionais e atividade recente.
- **Inventário (`inventario.html`):** listagem dos ativos operacionais com filtros visuais, busca e situação em tempo real (ocultando automaticamente itens descartados ou reaproveitados).
- **Gestão de Equipamentos (`equipamento.html`):** tombamento de novos ativos, edição de dados técnicos, localização, responsável e histórico de movimentações.
- **Manutenção (`manutencao.html`):** abertura, acompanhamento e encerramento de chamados de reparo ou revisão preventiva com níveis de prioridade.
- **Descarte e Reaproveitamento (`descarte.html`):** gestão de baixa patrimonial para itens obsoletos, registro de reaproveitamento e histórico completo de baixas concluídas.

## Tecnologias Utilizadas

- **Front-End:** HTML5, CSS3, JavaScript (ES6+ modularizado em `js/api.js`, `js/main.js` e `js/ui.js`).
- **Back-End:** Node.js, Express, CORS, JWT (`jsonwebtoken`), Bcrypt e Nodemailer.
- **Banco de Dados & ORM:** Prisma ORM com SQLite (`prisma/dev.db`).
- **Documentação da API:** Swagger UI / OpenAPI 3.0 (`/api-docs`).
- **Automação & Containers:** Scripts unificados (`iniciar.sh` para Linux/macOS e `iniciar.bat` para Windows), `Dockerfile` e `docker-compose.yml`.

## Benchmarking

- **NetBox:** referência em documentação de infraestrutura, IPAM e inventário de dispositivos.
- **Snipe-IT:** referência em patrimônio, responsáveis e ciclo de vida de ativos.
- **GLPI:** referência em inventário integrado a chamados e manutenção.

O NetStock combina a visão técnica do NetBox com a leitura operacional de ferramentas de patrimônio, mantendo uma interface compacta e objetiva para equipes de redes.

## Identidade

O nome une *network* e *stock*. A logo representa uma caixa de inventário conectada por nós de rede. A paleta usa azul-marinho para confiança, ciano para conectividade e verde para disponibilidade.

## Como Executar o Projeto

### 1. Pré-requisitos
- [Node.js](https://nodejs.org/) (v18 ou superior)
- [Python 3](https://www.python.org/) (utilizado pelo script local para servir o front-end estático na porta `5500`)

### 2. Configuração do Back-End
Entre na pasta do servidor, instale as dependências e configure as variáveis de ambiente:

```bash
cd server
npm install
cp .env.example .env
npx prisma generate
npx prisma db push
