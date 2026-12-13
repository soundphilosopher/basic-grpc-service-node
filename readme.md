# 🚀 Basic gRPC Service: The TypeScript Edition

[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![gRPC](https://img.shields.io/badge/gRPC-4285F4?style=for-the-badge&logo=grpc&logoColor=white)](https://grpc.io/)
[![Fastify](https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white)](https://www.fastify.io/)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Buf](https://img.shields.io/badge/Buf-235BDB?style=flat&logo=buf&logoColor=white)](https://buf.build/)
[![ConnectRPC](https://img.shields.io/badge/ConnectRPC-654FF0?style=flat&logo=connect&logoColor=white)](https://connectrpc.com/)
[![HTTP/2](https://img.shields.io/badge/HTTP%2F2-Enabled-green?style=flat)](https://http2.github.io/)
[![TLS](https://img.shields.io/badge/TLS-Secured-green?style=flat&logo=letsencrypt&logoColor=white)](https://en.wikipedia.org/wiki/Transport_Layer_Security)

> *"Why write boring microservices when you can build something that actually talks back?"*

Welcome to the most entertaining basic gRPC service you'll ever encounter! This isn't just another "Hello World" - it's a fully-featured gRPC service that includes an ELIZA-style therapist, background processing simulation, and all the modern TypeScript/Node.js goodness you crave.

## ✨ What Makes This Special?

🎭 **Three Distinct Personalities in One Service:**
- **Hello**: Your friendly neighborhood greeter with CloudEvent superpowers
- **Talk**: A streaming ELIZA therapist bot (because who doesn't need therapy while debugging?)
- **Background**: A process simulator that pretends to spin up services across different protocols

🔒 **Security First**: Local TLS certificates with `mkcert` (because even localhost deserves encryption)

⚡ **Modern Stack**: ConnectRPC + Fastify + TypeScript + Buf CLI (the cool kids' table)

🌊 **Streaming Ready**: Both client and server streaming, because sometimes one message just isn't enough

## 🛠️ Prerequisites

All you really need is **[mise](https://mise.jdx.dev)** – the polyglot tool manager that installs everything else for you (like a butler, but for binaries):

```bash
# macOS / Linux (Homebrew)
brew install mise

# or the official installer
curl https://mise.run | sh
```

mise reads [`mise.toml`](./mise.toml) and takes care of:

- **Node.js** (LTS, because obviously)
- **yarn** (classic v1, matching `yarn.lock`)
- **[Buf CLI](https://buf.build)** (the protobuf Swiss Army knife)
- **mkcert** (for those sweet, sweet local certificates)
- **grpcurl** (for showing off)

## 🚀 Getting Started

### 1. Clone & Install the Tools
```bash
git clone <your-repo>
cd basic-grpc-service-node
mise trust      # allow mise to use this project's mise.toml
mise install    # install node, yarn, buf, mkcert & grpcurl
```

### 2. Set Everything Up
```bash
mise run setup
```
*Installs dependencies, creates local TLS certificates that your machine actually trusts, and lets Buf transform your `.proto` files into beautiful TypeScript. It's like a protobuf makeover show!*

### 3. Start the Show
```bash
mise run start   # run with tsx
mise run dev     # ...or restart automatically on file changes
mise run serve   # ...or compile to ./dist and run the JavaScript
```

🎉 **Boom!** Your gRPC service is now running on `https://127.0.0.1:8443` with all the bells, whistles, and TLS goodness.

### 4. Prove It Works
```bash
mise run test
```
*Starts the server, waits for the health check, fires every method at it with grpcurl and shuts it down again. Trust, but verify.*

## 🧰 mise Tasks

Run `mise tasks` for the full list. The highlights:

| Task | What it does |
|------|--------------|
| `mise run setup` | `install` + `certs` + `generate` in one go |
| `mise run install` | Install node dependencies with yarn |
| `mise run certs` | Install the mkcert CA and create `certs/local.{crt,key}` |
| `mise run generate` | Regenerate the SDK in `./sdk` with Buf (alias: `gen`) |
| `mise run proto:lint` | Lint the project's own protos |
| `mise run proto:format` | Format protos in place |
| `mise run proto:breaking` | Check for breaking changes against `main` |
| `mise run typecheck` | Type-check without emitting files |
| `mise run build` | Compile TypeScript to `./dist` |
| `mise run start` / `dev` / `serve` | Run the server (tsx / watch mode / compiled) |
| `mise run test` | End-to-end check: start server, run all grpcurl calls, stop server |
| `mise run grpc:<method>` | Call a single method against a running server (see below) |

Tasks that produce files (`install`, `certs`, `generate`, `build`) skip themselves when their outputs are already up to date.

## 🎪 Meet Your Service Methods

### 👋 `Hello` - The Friendly Greeter
**What it does:** Takes your message and wraps it in a CloudEvent like a present

```bash
# The mise way
mise run grpc:hello            # says hello to the "Universe"
mise run grpc:hello "mise"     # ...or to whoever you like
mise run buf:hello             # same call via buf curl

# Using buf curl (the modern way)
buf curl --schema ./proto -d '{"message": "Universe"}' \
  https://127.0.0.1:8443/basic.v1.BasicService/Hello

# Using grpcurl (the classic way)
grpcurl 127.0.0.1:8443 basic.v1.BasicService/Hello -d '{"message": "Universe"}'
```

**Response:** A CloudEvent containing a greeting that would make your grandmother proud.

### 💬 `Talk` - Your Personal Streaming Therapist
**What it does:** Engages you in meaningful conversation using ELIZA-style responses. It's like having a therapist, but one that runs on your localhost.

```bash
# The mise way
mise run grpc:talk

# Stream some deep thoughts by hand
cat <<EOM | grpcurl 127.0.0.1:8443 basic.v1.BasicService/Talk
{"message": "Hello doctor"}
{"message": "I feel anxious about my code"}
{"message": "Why do my tests always fail?"}
{"message": "goodbye"}
EOM
```

**Pro tip:** The therapist recognizes "bye", "exit", "goodbye", and "quit" as session-ending cues. It's very respectful of boundaries.

### ⚙️ `Background` - The Process Whisperer
**What it does:** Simulates spinning up multiple background services across different protocols (REST, gRPC, GraphQL, WebSockets, you name it). Streams progress updates every 2 seconds.

```bash
# The mise way (defaults to 3 processes)
mise run grpc:background 5

# Start 5 imaginary services
buf curl --schema ./proto -d '{"processes": 5}' \
  https://127.0.0.1:8443/basic.v1.BasicService/Background
```

**What you'll see:** Real-time updates as "services" start up across random protocols. It's like `docker-compose up` but with more imagination and less disk space usage.

## 🕵️ Service Discovery & Introspection

### List All Services
```bash
# mise way
mise run grpc:list

# Modern way
buf curl --schema ./proto https://127.0.0.1:8443 --list-services

# Classic way
grpcurl 127.0.0.1:8443 list
```

### Check Health
```bash
mise run grpc:health
```

### Explore Methods
```bash
# mise way
mise run grpc:describe

# See what BasicService can do
buf curl --schema ./proto https://127.0.0.1:8443/basic.v1.BasicService --list-methods

# Or the grpcurl way
grpcurl 127.0.0.1:8443 list basic.v1.BasicService
```

## 🏗️ Architecture Highlights

### The Stack
- **Fastify**: Because Express is so 2019
- **ConnectRPC**: gRPC for the web-first world
- **TypeScript**: Because `any` is not a type (fight me)
- **Buf**: Protobuf management that doesn't make you cry
- **mise**: One file to install the tools and run the tasks
- **HTTP/2 + TLS**: Because we're not animals

### The Magic Sauce
- **CloudEvents**: Every response is wrapped in a CloudEvent because standards matter
- **Graceful Shutdown**: SIGINT/SIGTERM handling that would make a Unix admin proud
- **Health Checks**: Built-in health endpoint (because monitoring is love)
- **Reflection API**: Your gRPC client can discover services dynamically
- **Structured Logging**: Pino-powered logs that actually help debug

## 🎯 What's Next?

- [ ] **Unit Tests** (because future you will thank present you)
- [x] **Integration Tests** (trust, but verify – `mise run test`)
- [ ] **Docker Support** (containerize all the things!)
- [ ] **Kubernetes Manifests** (because why not?)
- [ ] **More Streaming Methods** (the streams must flow)
- [ ] **Authentication** (not all requests are created equal)

## 🤔 Why This Exists

This service started as a simple "Hello World" gRPC example but evolved into something more interesting. It demonstrates:

- Modern TypeScript gRPC development with ConnectRPC
- Proper TLS setup for local development
- Streaming patterns (both client and server-side)
- CloudEvents integration
- Service reflection and health checks
- Graceful shutdown patterns

Plus, who doesn't need a therapist that speaks Protocol Buffers?

## 🎭 Fun Facts

- The `Talk` service implements ELIZA, one of the first chatbot programs from the 1960s
- Background processes are randomly assigned protocols from a list of 10 different types
- Every response includes CloudEvents metadata because we believe in standards
- The service supports both HTTP/1.1 and HTTP/2 because we're inclusive like that

---

*Built with ❤️, ☕, and a healthy dose of TypeScript strictness*

**Questions? Issues? Existential Crises?** Open an issue and let's talk! (Or use the Talk method - it's a good listener.)
