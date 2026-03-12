# Pudel Documentation

Welcome to the official Pudel documentation! Pudel is an AI-powered Discord bot framework with an annotation-based plugin system.

**Current Version: 2.2.0**

---

## What's New in v2.0.0

### 🎉 Annotation-Based Plugin System
- **Spring Boot-like development** — `@Plugin`, `@SlashCommand`, `@TextCommand`
- **Zero boilerplate** — Core handles registration, sync, and cleanup
- **Lifecycle annotations** — `@OnEnable`, `@OnDisable`, `@OnShutdown`
- **Hot-reload support** — Update plugins without restart

### ⚠️ Breaking Changes
- `PudelPlugin` interface is **deprecated**
- `SimplePlugin` class is **deprecated**
- Manual `syncCommands()` no longer required

---

## Quick Links

| Guide | Description |
|-------|-------------|
| [🚀 Getting Started](./getting-started) | Quick setup guide |
| [🔌 Plugin Development](./plugin-development) | **NEW!** Annotation-based plugins |
| [📖 Commands](./commands) | Full command reference |
| [⚙️ Configuration](./configuration) | Configuration options |
| [🤖 Agent System](./agent) | AI data management |
| [🌐 REST API](./api) | API reference |
| [🎙️ Voice & DAVE](./voice-dave) | Voice features |
| [💳 Subscriptions](./subscription) | Tier system |
| [⚖️ Licensing](./licensing) | License guide |
| [🏠 Self-Hosting](./self-hosting) | Host your own |
| [📋 Cheat Sheet](./cheatsheet) | Quick reference |
| [❓ FAQ](./faq) | Common questions |

---

## Features

### 🤖 AI-Powered Conversations
- Local LLM via Ollama (no cloud required)
- Per-guild personality customization
- Semantic memory with vector search (pgvector)
- Agent tools API for custom AI capabilities

### 🔌 Annotation-Based Plugin System
```java
@Plugin(name = "MyPlugin", version = "1.0.0")
public class MyPlugin {

    @SlashCommand(name = "hello", description = "Say hello")
    public void hello(SlashCommandInteractionEvent event) {
        event.reply("Hello! 👋").queue();
    }

    @OnShutdown
    public boolean shutdown(PluginContext ctx) {
        return true; // Graceful cleanup
    }
}
```

### 🛡️ Enterprise Ready
- Per-guild PostgreSQL schemas
- RSA JWT authentication
- REST API for integrations
- Docker deployment with hot-reload

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Discord                              │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                      JDA 6                                  │
│            (Discord API + DAVE Protocol)                    │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                    Pudel Core                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Annotation-Based Plugin System             │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │   │
│  │  │ ClassLoader │  │ Annotation  │  │ Plugin      │   │   │
│  │  │ (JAR + hot) │  │ Processor   │  │ Service     │   │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘   │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌──────────────────┐  ┌──────────────────┐                 │
│  │  Built-in Cmds   │  │   AI Brain       │                 │
│  │  @SlashCommand   │  │ (LLM + Memory)   │                 │
│  └──────────────────┘  └──────────────────┘                 │
└─────────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│  PostgreSQL + pgvector          Ollama (Local LLM)          │
└─────────────────────────────────────────────────────────────┘
```

---

## Module Structure

| Module | License | Purpose |
|--------|---------|---------|
| `pudel-api` | MIT | Plugin Development Kit |
| `pudel-core` | AGPLv3 + Exception | Bot core |
| `pudel-model` | AGPLv3 | AI/ML components |

The **Plugin Exception** allows proprietary plugins using only `pudel-api` to interact with `pudel-core`.

---

## Quick Start

```bash
# Clone
git clone https://github.com/World-Standard-Group/Pudel-Spring-Boot.git
cd Pudel-Spring-Boot

# Build
mvn clean package -DskipTests

# Configure
cp .env.example .env
# Edit .env with your Discord token

# Run
java -jar pudel-core/target/pudel-core-2.2.0.jar
```

See [Getting Started](./getting-started) for detailed setup.

---

*Last updated: 2026-02-03 for Pudel v2.2.0*
