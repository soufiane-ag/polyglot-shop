# PolyglotShop — Polyglot Persistence E-Commerce Platform (.NET 8)

An **ASP.NET Core MVC (.NET 8)** e-commerce web application demonstrating **Polyglot Persistence** by combining **MongoDB** (document store & transactional source of truth) with **Neo4j** (native property graph for real-time product recommendations), bridged by an automatic, auditable synchronization pipeline (`IGraphSyncService`).

> For deep schema diagrams, Cypher queries, and the full presentation walkthrough, see [DOCS_ARCHITECTURE.md](DOCS_ARCHITECTURE.md).

## Key Features

- **Polyglot Persistence Architecture**
  - **MongoDB (`PolyglotShopDb`)**: Authoritative store for `Users`, `Categories`, `Products` (Decimal128 pricing & atomic inventory decrements), 1-to-1 `Carts` with embedded items, and immutable `Orders` snapshots.
  - **Neo4j (`neo4j`)**: Property graph storing lightweight projections (`:User`, `:Product`, `:Category`) and weighted relationships (`BELONGS_TO`, `PURCHASED`, `BOUGHT_TOGETHER`, `VIEWED`).
- **Real-Time Graph Recommendation Engine**
  - Multi-tier Cypher recommendation pipeline on product detail pages: **Frequently Bought Together** (`BOUGHT_TOGETHER` edge weight) → **Collaborative Filtering** (`Customers Also Bought`) → **Same-Category Graph Traversal** with automatic MongoDB hydration and graceful fallback.
- **Automatic Sync & Audit Trail**
  - Every catalog mutation, authenticated product view, and multi-item checkout automatically updates Neo4j via `IGraphSyncService` and writes structured logs to console and `logs/app-sync.log`.
- **Full E-Commerce & Admin Console**
  - Cookie authentication with BCrypt password hashing (`Customer` & `Admin` roles), category/search catalog browsing, persistent shopping cart, atomic checkout & order history, profile & password management, plus an **Admin Dashboard** comparing live MongoDB vs. Neo4j counts with full product, category, and order management.

## Tech Stack

- **Backend:** C#, ASP.NET Core MVC (.NET 8), Cookie Authentication, `BCrypt.Net-Next`
- **Databases:** MongoDB 7 (`MongoDB.Driver`), Neo4j 5.24 Community (`Neo4j.Driver`)
- **Frontend:** Razor Views, Bootstrap 5, Custom SVG Product Assets
- **Infrastructure:** Docker Compose (`mongodb` + `neo4j` with healthchecks)

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Docker & Docker Compose](https://docs.docker.com/compose/) (or local MongoDB + Neo4j instances)

## Installation & Setup

1. **Start MongoDB and Neo4j via Docker Compose**
   ```bash
   docker-compose up -d
   ```
   - MongoDB: `mongodb://localhost:27017`
   - Neo4j Browser: `http://localhost:7474` (default local dev credentials in `docker-compose.yml`: `neo4j` / `password123`)
   - Neo4j Bolt URI: `bolt://localhost:7687`

   > **Security tip:** For non-local environments, override credentials via environment variables (`MongoDbSettings__ConnectionString`, `Neo4jSettings__Password`) or `dotnet user-secrets` / `appsettings.Local.json` (gitignored).

2. **Run the application**
   ```bash
   dotnet run
   ```
   Open `http://localhost:5080` in your browser. On startup, `DatabaseSeeder` automatically creates indexes, seeds 5 demo users, 10 categories, 100 products, and 18 historical orders in MongoDB, and syncs the entire graph to Neo4j.

## Seeded Demo Accounts

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@shop.local` | `Admin123!` |
| **Customer** | `student@shop.local` | `Student123!` |
| **Customer (Peer)** | `alex@shop.local` | `Student123!` |
