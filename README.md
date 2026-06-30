# 💼 Carteira de Investimentos — Rust Fullstack

Projeto fullstack desenvolvido em Rust como entrega do desafio **Santander 2026 - Rust AI Developer** na DIO. A aplicação permite cadastrar ativos de investimento, comprar ativos como usuário autenticado e acompanhar o desempenho da carteira com histórico de compras.

---

## 📌 O que o projeto faz

- **Gerenciar ativos** (criar, listar e atualizar) via API REST protegida por autenticação de administrador
- **Autenticar usuários** com login/registro unificado — no primeiro acesso a conta é criada automaticamente
- **Comprar ativos** e associá-los ao usuário autenticado com quantidade e valor de compra
- **Exibir a carteira** com valor atual, variação por ativo (`value_delta`) e histórico completo de compras
- **Renderizar interface web** com templates HTML gerados no servidor via Askama

---

## 🛠️ Tecnologias utilizadas

| Camada | Tecnologia |
|---|---|
| Linguagem | [Rust](https://www.rust-lang.org/) |
| Web framework | [Axum](https://github.com/tokio-rs/axum) |
| Banco de dados | [PostgreSQL](https://www.postgresql.org/) |
| Queries tipadas | [SQLx](https://github.com/launchbadge/sqlx) com macros em tempo de compilação |
| Migrações | SQLx CLI (`sqlx migrate`) |
| Autenticação | JWT + Cookies HTTP-only (`axum-extra`) |
| Hash de senha | `bcrypt` / `argon2` (via `auth` module) |
| Templates HTML | [Askama](https://github.com/djc/askama) com filtros customizados |
| Variáveis de ambiente | `dotenvy` (arquivo `.env`) |
| Logs e rastreamento | `tracing` + `tracing-subscriber` |
| Erros | `color-eyre` |
| Container | Docker + Docker Compose |
| Testes | `sqlx::test` + `insta` (snapshot testing) |

---

## 📂 Estrutura do projeto

```
.
├── Cargo.toml
├── compose.yml                        # PostgreSQL via Docker
├── migrations/
│   ├── ..._create_assets.up.sql       # Tabela de ativos disponíveis
│   ├── ..._create_users.up.sql        # Tabela de usuários
│   └── ..._create_owned_assets.up.sql # Relacionamento usuário ↔ ativo + histórico
├── src/
│   ├── main.rs                        # Ponto de entrada (tokio::main)
│   ├── app.rs                         # AppState, setup de rotas e tracing
│   ├── models.rs                      # Asset, UserRecord, OwnedAsset, PurchaseHistory
│   ├── repository.rs                  # Camada de acesso ao banco (SQLx queries)
│   ├── error.rs                       # AppError centralizado
│   ├── auth/
│   │   ├── admin.rs                   # Extractor Admin (Bearer token de admin)
│   │   └── user.rs                    # Extractor User + UnauthenticatedUser (JWT cookie)
│   └── routes/
│       ├── api.rs                     # GET/POST/PATCH /api/assets (protegido por Admin)
│       ├── frontend.rs                # Rotas HTML: /, /login, /logout, /assets
│       ├── fixtures/
│       │   └── bitcoin_asset.sql      # Fixture para testes
│       └── snapshots/                 # Snapshots insta dos testes de API
└── templates/
    ├── login.html                     # Página de login / registro
    └── assets.html                    # Dashboard da carteira
```

---

## 🌐 Rotas da aplicação

### Interface Web

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/` | Redireciona para `/assets` (logado) ou `/login` |
| `GET` | `/login` | Exibe o formulário de login |
| `POST` | `/login` | Autentica; registra automaticamente se usuário não existir |
| `GET` | `/logout` | Remove o cookie de sessão e redireciona para `/login` |
| `GET` | `/assets` | Dashboard da carteira do usuário autenticado |
| `POST` | `/assets` | Registra a compra de um ativo (`asset_id`, `unit_value`, `quantity`) |

### API REST (`/api`) — requer token de Admin

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/api/assets` | Lista todos os ativos disponíveis |
| `POST` | `/api/assets` | Cria um novo ativo (`name`, `unit_value`) |
| `PATCH` | `/api/assets` | Atualiza nome e/ou valor de um ativo existente |

---

## ▶️ Como executar

### Pré-requisitos

- [Rust](https://rustup.rs/) (edição estável)
- [Docker](https://www.docker.com/) e Docker Compose
- [SQLx CLI](https://github.com/launchbadge/sqlx/tree/main/sqlx-cli):

```bash
cargo install sqlx-cli --no-default-features --features postgres
```

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/matheusf2003/santander-rust-wallet.git
cd santander-rust-wallet

# 2. Crie o arquivo de variáveis de ambiente
cp .env.example .env
# Edite o .env com sua DATABASE_URL e segredo JWT

# 3. Suba o banco de dados
docker compose up -d

# 4. Execute as migrações
sqlx migrate run

# 5. Compile e execute
cargo run
```

A aplicação ficará disponível em `http://localhost:3000`.

> **Login:** acesse `/login`, informe qualquer usuário e senha. Se o usuário não existir, ele é criado automaticamente no primeiro acesso.

---

## 🧪 Como testar

Os testes usam `sqlx::test` (banco isolado por teste) e **snapshot testing** com `insta`.

```bash
# Rodar todos os testes
cargo test

# Revisar snapshots (quando houver divergência)
cargo insta review
```

Os testes cobrem:

| Teste | O que verifica |
|---|---|
| `test_create_asset` | Cria um ativo e valida campos + snapshot JSON |
| `test_list_assets` | Lista ativos com fixture `bitcoin_asset.sql` |
| `test_update_asset` | Atualiza nome e valor via PATCH |

---

## 🚀 Melhoria implementada

> **Compra de ativos com histórico e variação de valor**

Além da estrutura base, implementei o fluxo completo de **compra e acompanhamento de ativos**:

**`owned_assets` — tabela de posições do usuário**
Cada compra registra `user_id`, `asset_id`, `quantity_owned`, `bought_for` e um `timestamp`. Isso permite rastrear o histórico completo de cada ativo na carteira.

**Query agregada no repositório**
A função `list_owned_assets` usa `JSON_AGG` + `JSON_BUILD_OBJECT` para retornar, em uma única query, o total de unidades, a variação de valor atual (`value_delta = unidade_atual - preço_pago`) e o histórico de compras como JSON estruturado.

**Formulário de compra na interface**
A rota `POST /assets` recebe `asset_id`, `unit_value` e `quantity` via form HTML e registra a posição vinculada ao usuário autenticado.

**Filtro customizado no Askama**
Implementei o filtro `human_database` em `frontend.rs::filters` para formatar datas do banco (`OffsetDateTime`) no formato legível `AAAA-MM-DD HH:MM` diretamente nos templates HTML.

---

## 📚 O que aprendi

- Como estruturar uma aplicação web completa em Rust com separação clara entre **rotas, modelos, repositório e autenticação**
- Como usar as **macros `query_as!` do SQLx** para queries com verificação de tipos em tempo de compilação
- Como implementar **autenticação com JWT e cookies HTTP-only** sem frameworks de alto nível
- Como usar **extractors do Axum** (`FromRequestParts`) para injetar `Repository`, `User` e `Admin` nas handlers de forma ergonômica
- Como fazer **snapshot testing** com `insta` e isolar testes de banco com `sqlx::test`
- Como criar **filtros customizados no Askama** para formatar dados diretamente nos templates
- Como gerenciar o ambiente de desenvolvimento com **Docker Compose + dotenvy**

---

## 📎 Referências

- [Repositório base do desafio (DIO)](https://github.com/digitalinnovationone/rust-fullstack-carteira-investimentos)
- [Documentação do Axum](https://docs.rs/axum)
- [Documentação do SQLx](https://docs.rs/sqlx)
- [Documentação do Askama](https://docs.rs/askama)
- [Crate insta — snapshot testing](https://insta.rs)
