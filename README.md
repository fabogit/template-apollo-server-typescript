# apollo-server-typescript

> A standalone TypeScript GraphQL microservice built on Apollo Server 4, featuring top-level await bootstrapping, schema introspection, and Apollo Sandbox tooling.

**Inception (First Commit):** `2025-02-12` • **Batch / Horizon:** `batch-2024-2025` • **Architecture Domain:** `Standalone GraphQL Services`

---

## 📌 Architecture & Overview

`apollo-server-typescript` provides a clean, minimal reference architecture for deploying standalone GraphQL microservices with Apollo Server 4 and TypeScript. Built for Node.js 20+ runtimes utilizing native ECMAScript Modules (ESM) and top-level `await`, it demonstrates how to bootstrap Apollo Server without external Express boilerplate using `startStandaloneServer`.

The service illustrates fundamental GraphQL schema definition language (SDL), resolver function contracts, schema introspection, and zero-configuration Apollo Sandbox integration.

```
                              +-----------------------------------------------+
                              |           apollo-server-typescript            |
                              |                 (Port: 4000)                  |
                              |                                               |
[ GraphQL Client / Sandbox ]  |  +--------------------+                       |
       |                      |  | Apollo Sandbox     |                       |
       | POST / (GraphQL Ops) |  | (Introspection: T) |                       |
       v                      |  +---------+----------+                       |
+---------------------------+ |            |                                  |
| Standalone Apollo Server  +-+->+---------v----------+                       |
| (startStandaloneServer)   | |  | ApolloServer Core  |                       |
+---------------------------+ |  | (Schema Compilation)                       |
                              |  +---------+----------+                       |
                              |            |                                  |
                              |            v                                  |
                              |  +--------------------+                       |
                              |  | TypeDefs (SDL)     |                       |
                              |  | (Book, Query)      |                       |
                              |  +---------+----------+                       |
                              |            |                                  |
                              |            v                                  |
                              |  +--------------------+  +------------------+ |
                              |  | Root Resolvers     |->| Static Dataset   | |
                              |  | (Query.books)      |  | (Book Records)   | |
                              |  +--------------------+  +------------------+ |
                              +-----------------------------------------------+
```

* **Context:** Architectural baseline and starter template evaluating Apollo Server 4 standalone server ergonomics, TypeScript compilation pipelines, and Apollo Sandbox tooling.
* **Key Patterns:**
  * **Standalone Server Isolation:** Deploying Apollo Server via `@apollo/server/standalone` to eliminate separate Express middleware configuration.
  * **Top-Level Await Execution:** Leveraging modern ESM asynchronous module loading to initialize network sockets cleanly.
  * **Schema Definition Language (SDL):** Declarative type contracts (`#graphql` template literal tags) defining fields, types, and root query schemas.
  * **Interactive Apollo Sandbox:** Browser-based GraphQL query editor and schema explorer enabled via introspection.

---

## 🛠 Tech Stack

* **GraphQL Core:** `@apollo/server` ^4.11.3, `graphql` ^16.10.0
* **Language & Runtime:** TypeScript 5.7.3, Node.js (>= 20), ESM (`"type": "module"`)
* **Type Definitions:** `@types/node` 22.13.1
* **Package Management:** pnpm

---

## ✨ Features & Schema Interfaces

* **Zero-Boilerplate Bootstrapping:** Self-contained HTTP server requiring no external framework dependencies.
* **Introspection & Sandbox:** Real-time schema validation and explorer integration on port 4000.
* **TypeScript Compilation:** Strict TypeScript configuration compiling to `./dist/index.js`.
* **Sample GraphQL Document:** Preconfigured query example in [`src/query.gql`](./src/query.gql).

### Key GraphQL Schema Operations

| Type | Operation Signature | Description |
|---|---|---|
| `QUERY` | `books: [Book]` | Retrieve array of book entities containing title and author fields. |

---

## 🚀 Getting Started

### Prerequisites

* Node.js `>= 20.0.0`
* pnpm (`npm install -g pnpm`)

### Installation

```bash
# Clone the repository
git clone https://github.com/fabogit/template-apollo-server-typescript.git
cd template-apollo-server-typescript

# Install dependencies
pnpm install
```

### Compiling and Running the Server

```bash
# Compile TypeScript and start server (listens on port 4000)
pnpm run start
```

Navigate to [http://localhost:4000](http://localhost:4000) to open the Apollo Sandbox Explorer.

### Executing Sample Query

In Apollo Sandbox, execute:

```graphql
query GetBooks {
  books {
    title
    author
  }
}
```

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
