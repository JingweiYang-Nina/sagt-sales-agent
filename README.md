# Sagt: A LangGraph Multi-Agent System for Retail Sales

**English** | [中文](README.zh-CN.md)

## Overview

Sagt is a sales agent system for in-store retail sales associates. It aggregates multi-source business data for a single customer (customer profile, WeCom chats, WeChat Customer Service records, the tag taxonomy and WeChat Shop orders) and uses an LLM to perform five tasks — **customer profiling, customer tagging, chat suggestions, customer service suggestions and schedule suggestions** — plus free-form conversation. It helps sales associates maintain customer relationships and improves sales efficiency and service quality.

The system is orchestrated with **LangGraph**. The main graph loads customer context sequentially, then **intent detection** routes the request through conditional edges to the matching task subgraph. For tasks that modify customer records (profile, tags, schedule), a confirmation node uses **interrupt to implement Human-in-the-Loop review**, and only confirmed results are written to **LangGraph Store long-term memory**. Execution is **streamed** to the front end so progress through each node is shown in real time. The service is deployed with **Docker Compose** (langgraph-api + PostgreSQL + Redis), with end-to-end observability through self-hosted **Langfuse**.


| Task | Subgraph | Output | Human review | Action after confirmation |
| ---- | -------- | ------ | ------------ | ------------------------- |
| Customer profile | `profile_suggestion` | 20+ profile fields (occupation, family, purchase occasions, taste preferences, purchase frequency and spend, etc.) | Yes | Write customer record to Store |
| Customer tags | `tag_suggestion` | Tag recommendations based on the global tag taxonomy | Yes | Write to Store, sync WeCom customer tags |
| Chat suggestion | `chat_suggestion` | Suggested next reply + rationale | No | Return directly |
| Customer service suggestion | `kf_chat_suggestion` | Reply suggestion for the WeChat Customer Service channel | No | Return directly |
| Schedule suggestion | `schedule_suggestion` | Detects commitments in the chat and generates a schedule time and content | Yes | Create a WeCom calendar event |
| Free conversation | `sagt_sub_graph_talk` | Answers natural-language questions from the sidebar input box using customer context | No | Return directly |


**Deployment options**:

- **Local development**: start the agent service with `langgraph dev` and use LangGraph Studio to visualise and interactively debug the graph
- **Docker Compose**: build a business image from `langchain/langgraph-api` and deploy it together with PostgreSQL and Redis in one command
- **Standalone**: run the business image as a single container connected to separately deployed PostgreSQL and Redis
- **Observability**: Langfuse runs on a separate ECS instance and receives agent run traces



## Core Modules



### sagt_agent: core analysis engine

**Responsibility**: analyse customer data to support sales associates in maintaining customer relationships.

- **Chat suggestions**: generate personalised talking points and rationale from chat history and purchase preferences
- **Automatic tagging**: analyse customer characteristics and recommend tags from the company's tag taxonomy
- **Schedule management**: create schedule entries and calendar reminders from commitments made in chats
- **Customer profiling**: analyse chats and orders in depth to build a customer profile covering preferences, needs and spending power
- **Customer service suggestions**: generate reply suggestions for enquiries on the WeChat Customer Service channel



### sagt_client: agent API client

**Responsibility**: wrap the Sagt agent API and provide standard interfaces for data access and operations.

- **API wrapper**: wraps Assistants / Threads / Runs calls, interrupt lookup and resume on top of langgraph-sdk
- **Data management**: wraps Store reads and writes for reading, writing and updating agent data
- **Memory maintenance**: initialises and maintains long-term customer relationship memory



### sagt_admin: admin console

**Responsibility**: provide a visual management and monitoring interface for the Sagt system.

- **Employees**: view authorised employees
- **Customers**: view each employee's customers, with their profiles and tags
- **Chat monitoring**: view chat records and communication history between employees and customers
- **Service records**: view customers' WeChat Customer Service interactions
- **Orders**: view customers' WeChat Shop orders and purchase behaviour



### sagt_sidebar: sales associate sidebar

**Responsibility**: the interface where sales associates interact with the agent and review its actions (human oversight).

- **Chat interface**: a web UI for natural-language interaction with the agent
- **Menu actions**: preset entries for the five business scenarios — profile, tags, chat suggestion, customer service suggestion and schedule suggestion
- **Free-form questions**: the input box accepts natural-language questions, which intent detection routes to a task or to free conversation
- **Real-time streaming**: shows each execution stage and its result as it happens
- **Interrupt confirmation**: when the agent needs a human decision, a confirmation view lets the associate confirm, discard or regenerate



## Tech Stack


| Area | Tools |
| ---- | ----- |
| Agent orchestration | LangGraph (StateGraph, subgraphs, conditional edges, reducers, interrupt / Command) |
| Agent service | LangGraph Server (`langgraph dev` / `langgraph-api` image), custom auth `auth.py`, custom routes `webapp.py` |
| LLM | Qwen qwen-plus (DashScope OpenAI-compatible API) |
| Structured output | Pydantic (JSON Schema + examples injected into the prompt) |
| Memory | Checkpointer (thread-level short-term memory), Store (cross-session long-term memory) |
| Persistence and queue | PostgreSQL 16 (checkpoint / Store persistence), Redis 6 (task queue and streaming messages) |
| Client | langgraph-sdk (Assistants / Threads / Runs / Store API) |
| Admin console | Flask + Jinja2 |
| Sidebar | FastAPI (StreamingResponse) + plain HTML / CSS / JavaScript |
| Observability | Langfuse (self-hosted), LangSmith, LangGraph Studio |
| Integrations | WeCom API (customer tags `mark_tag`, schedules `oa/schedule/add`, app message notifications) |
| Deployment | Docker, Docker Compose, uv |
| Runtime | Alibaba Cloud ECS (agent: 2 vCPU / 4 GiB; Langfuse: 4 vCPU / 8 GiB), Alibaba Cloud Linux 3 |




## Architecture



### Overall architecture

```mermaid
flowchart LR
    U1["sagt_sidebar :8000<br/>sales associate sidebar"] -->|Runs API + streaming| API
    U2["sagt_admin :5000<br/>admin console"] -->|Store API| API
    C["sagt_client<br/>data management / debugging"] -->|HTTP| API
    subgraph S["Sagt agent service :2024"]
        API["Auth<br/>Assistants / Threads / Runs / Store"] --> G["sagt graph"]
    end
    G <--> PG[("PostgreSQL<br/>Checkpoint + Store")]
    API <--> RD[("Redis<br/>task queue / streaming")]
    G -->|OpenAI-compatible API| LLM["qwen-plus"]
    G -->|WeCom API| WX["tags / schedules / notifications"]
    G -.->|Trace| LF["Langfuse"]
```





### Agent main graph

```mermaid
flowchart TD
    A["cleanup_state"] --> B["sagt_welcome_message"]
    B --> C["load_welcome_message_node"]
    C --> D["load_employee_info_node"]
    D --> E["load_tag_setting_node"]
    E --> F["load_customer_info_node"]
    F --> G["load_chat_history_node"]
    G --> H["load_kf_chat_history_node"]
    H --> I["load_order_history_node"]
    I --> J{"intent_detection"}
    J -.-> K1["profile_suggestion"]
    J -.-> K2["tag_suggestion"]
    J -.-> K3["chat_suggestion"]
    J -.-> K4["kf_chat_suggestion"]
    J -.-> K5["schedule_suggestion"]
    J -.-> K6["talk (free conversation)"]
    K1 --> L["task_result_confirm"]
    K2 --> L
    K3 --> L
    K4 --> L
    K5 --> L
    K6 --> L
    L --> M["END"]
```



Solid lines are normal edges; dashed lines are conditional edges. Each task is implemented as a subgraph (for example, `profile_suggestion` runs `profile_welcome_node → profile_generate_node` internally), and subgraph events are pushed to the client under the `values|<subgraph>:<id>` namespace. Adding a new task type only requires a new subgraph and a registered route.

### Human-in-the-Loop review flow

```mermaid
flowchart LR
    A["Generate suggestion"] --> B["task_result_confirm<br/>interrupt()"]
    B --> C["Checkpoint persisted"]
    C --> D{"resume"}
    D -->|ok| E["Write to Store / WeCom"]
    D -->|discard| F["End"]
    D -->|recreate| A
```



The interrupt payload contains a task description and a before/after comparison (e.g. `old_profile` / `new_profile`). The client resumes execution on the same thread with `Command(resume=...)`. State is persisted in PostgreSQL, so review can happen asynchronously without depending on the request process staying alive.

### Deployment architecture

```mermaid
flowchart LR
    subgraph E1["ECS A (2 vCPU / 4 GiB)"]
        subgraph DC["docker compose"]
            API["langgraph-api<br/>sagt:v26.5<br/>2024 → 8000"]
            PG[("postgres:16")]
            RD[("redis:6")]
            API --> PG
            API --> RD
        end
        VOL["/docker_data_volume/sagt_data"] --- PG
        ADM["sagt_admin :5000"] --> API
        SB["sagt_sidebar :8000"] --> API
    end
    subgraph E2["ECS B (4 vCPU / 8 GiB)"]
        LF["Langfuse :3000<br/>web / worker / PostgreSQL / ClickHouse / Redis / MinIO"]
    end
    API -.->|private-network trace| LF
```



- The business image `sagt:v26.5` is built on `langchain/langgraph-api:3.12-wolfi`, packages `src/` and its dependencies, and registers the graph and custom routes via `LANGSERVE_GRAPHS` and `LANGGRAPH_HTTP`
- The PostgreSQL data directory is mounted on a host volume, so memory data survives container rebuilds
- Langfuse is resource-heavy (ClickHouse and other components), so it runs on its own instance and receives traces over the private network; customer data never leaves the private network



## Directory Structure

```
sagt-sales-agent/
├── sagt_agent/                     # Agent service
│   ├── src/
│   │   ├── graphs/sagt_graph/      # Main graph (sagt_graph.py), State, loader nodes and 6 subgraphs
│   │   │   ├── sagt_sub_graph_profile/
│   │   │   ├── sagt_sub_graph_tag/
│   │   │   ├── sagt_sub_graph_chat_suggestion/
│   │   │   ├── sagt_sub_graph_kf_chat_suggestion/
│   │   │   ├── sagt_sub_graph_schedule/
│   │   │   └── sagt_sub_graph_talk/
│   │   ├── llm/                    # Prompts and model calls for intent detection, task generation and free conversation
│   │   ├── models/                 # Pydantic structured-output models (SagtBaseModel)
│   │   ├── store/                  # Store access wrapper
│   │   ├── tools/                  # Store tools, WeCom tools
│   │   ├── utils/                  # Logging, time formatting, debug aspects
│   │   ├── auth/                   # Custom auth
│   │   └── webapp/                 # Custom HTTP routes
│   ├── test/llm_test/              # Unit tests for intent detection, task generation and schemas
│   ├── langgraph.json              # Graph registration, auth, custom routes, runtime config
│   ├── sagt.dockerfile             # Business image build
│   ├── docker-compose.yml          # langgraph-api + PostgreSQL + Redis
│   └── .env.example
├── sagt_client/                    # Client SDK and debugging scripts
│   ├── agent_client/               # Task calls, interrupt lookup and resume
│   └── store_client/               # Store reads/writes, data initialisation
│       └── data/
├── sagt_admin/                     # Admin console (Flask)
│   ├── sagt_store_api/
│   ├── templates/
│   ├── static/
│   └── sagt_admin_app.py
└── sagt_sidebar/                   # Sales associate sidebar (FastAPI)
    ├── sagt_agent_api/
    ├── sagt_web/                   # index.html / app.js / styles.css
    └── sagt_sidebar_app.py
```

Each of the four modules is an independent uv project with its own dependencies and `.env`.

## Core Features



### 1. Loading customer context

The first part of the main graph runs six loader nodes in order, writing employee info, the global tag taxonomy, customer info, WeCom chats, WeChat Customer Service records and WeChat Shop orders into State, where downstream subgraphs share them without repeated queries. Each node appends an execution record (node name, result code, message, exception list) to `node_result`, which uses an append reducer to form a traceable execution trail.

### 2. Intent detection and subgraph routing

`intent_detection` decides the task type and dispatches to the matching subgraph through conditional edges. Every subgraph has the same structure (prompt node → generation node) and returns a uniform result:

```json
{
  "task_result": "...",
  "task_result_explain": "...",
  "task_result_code": 0
}
```



### 3. Structured output

Each result type is defined as a Pydantic model, and the base class provides `get_schema_json()` and `get_example_json()`. When calling the LLM, the JSON Schema and an example are injected into the prompt with the constraint "return only valid JSON, no code fences, no undefined fields", so output can be parsed reliably and used directly for display and persistence.

### 4. Human-in-the-Loop review

Profile, tag and schedule tasks trigger `interrupt()` in `task_result_confirm`, providing a full review description and a before/after comparison, with an agreed resume payload:

- `ok`: confirm and write to Store; tags are synced via WeCom `mark_tag` (using tags under the app's own rule group), schedules are created via `oa/schedule/add`, and the associate is notified with an app message
- `discard`: abandon
- `recreate`: go back to the generation node and regenerate

Chat suggestions and customer service suggestions are read-only and do not modify data, so they return directly.

### 5. Long-term memory data model

Store organises data as `namespace + key + value`:


| Data | namespace | key |
| ---- | --------- | --- |
| Customer info and profile | `["external_user", follow_user_id]` | `external_id` |
| Tag taxonomy | `["tags_setting"]` | `tag_id` |
| WeCom chats | `["wxqy_msg", from_to_sorted_key]` | `msg_id` |
| WeChat Customer Service messages | `["wxkf_msg", external_id]` | `msg_id` |
| WeChat Shop orders | `["wxxd_order", union_id]` | `order_id` |


- **Multi-tenant isolation**: customer data is partitioned into namespaces by sales associate ID
- **Cross-system identity linking**: the WeCom `external_userid` and the WeChat Shop `openid` belong to different identity systems, so orders are linked to customers through `unionid`
- **Idempotent writes**: business primary keys are used as keys, so re-syncing overwrites rather than duplicating data



### 6. Assistant and thread management

A stable UUID generated from `{graph_id}_{user_id}_{external_id}` is used as the `assistant_id`, and the associate and customer are written into the `configurable` config on creation (`if_exists="do_nothing"`), giving each "associate × customer" pair one fixed Assistant. Threads map to business entities, making it easy to find and resume unfinished interrupts.

### 7. Streaming

The client subscribes to runs in `values` mode (including subgraph events). After each node finishes, the current State is pushed, and the sidebar renders the loading, generating and awaiting-confirmation stages in real time.

### 8. Observability

The agent reports to self-hosted Langfuse, which records the full call tree of every run: per-node latency, the prompt sent to the LLM, model output and token usage — used to find slow nodes, investigate bad output and estimate cost. During development, LangSmith tracing and LangGraph Studio visual debugging are also supported.

### 9. Sidebar run modes

In production the sidebar is mounted in the WeCom chat toolbar and gets the current chat's customer through the JS-SDK. Outside WeCom it runs standalone in a browser with a configured demo customer ID, which makes development, debugging and demos easier.

## Architectural Highlights

- **Modular design**: the agent service, client, admin console and sidebar are developed and deployed independently; tasks are added as subgraphs without affecting the main flow
- **Agent memory**: LangGraph Checkpointer and Store separate short-term execution state from long-term customer memory, persisted in PostgreSQL
- **API layer**: LangGraph Server exposes a single authenticated HTTP API, and the client SDK wraps all calls for easy integration
- **Controlled human oversight**: operations are tiered by risk — read-only suggestions return directly, while every write must be confirmed by a person, balancing efficiency and business safety
- **Observability**: end-to-end traces with a privately hosted observability service, meeting the requirement that customer data stays inside the private network



## Results


| Metric | Result |
| ------ | ------ |
| Graph size | 9 preparation / loader nodes + intent detection + 6 subgraphs (5 tasks + free conversation) + 1 confirmation node |
| Demo data | 1 sales associate, 1 customer, 8 WeChat Shop orders with matching chats and customer service records |
| Chat suggestion | All loader nodes return `execute_result_code = 0`; talking points and rationale are generated from chats and past preferences and returned directly with no interrupt |
| Customer profile | 20+ profile fields generated; the interrupt returns an old/new profile comparison, and after `resume` confirmation it is written to Store and visible in the admin console's customer detail page |
| Human-in-the-loop | Interrupt lookup and confirmed writes verified via the command line (`get_interrupt` / `resume_interrupt`) and the sidebar buttons |
| Resources | Agent, admin console and sidebar all run simultaneously on a 2 vCPU / 4 GiB ECS instance |




## Quick Start



### 1. Prerequisites

```bash
# Python 3.12 + uv
curl -LsSf https://astral.sh/uv/install.sh | sh

git clone https://github.com/JingweiYang-Nina/sagt-sales-agent.git
cd sagt-sales-agent
```



### 2. Configuration

```bash
cp sagt_agent/.env.example   sagt_agent/.env     # API_KEY, DEMO_USER_*, LANGSMITH_* / LANGFUSE_*, IMAGE_NAME
cp sagt_client/.env.example  sagt_client/.env    # SAGT_SERVER_URL, SAGT_USER_ID / PASSWORD
cp sagt_admin/.env.example   sagt_admin/.env     # ADMIN_USER_ID / PASSWORD
cp sagt_sidebar/.env.example sagt_sidebar/.env   # WEB_USER_ID / PASSWORD
```

The credentials that client, admin and sidebar use to access the agent must match `DEMO_USER_ID` / `DEMO_USER_PASSWORD` in `sagt_agent/.env`. If your LangSmith account is not in the default US region, set `LANGSMITH_ENDPOINT`.

### 3. Start the agent service

**Option 1: local development**

```bash
cd sagt_agent
uv sync
uv run langgraph dev --host 127.0.0.1 --port 2024
# Studio: https://smith.langchain.com/studio/?baseUrl=http://127.0.0.1:2024
```

**Option 2: Docker Compose**

```bash
cd sagt_agent
docker build -f sagt.dockerfile -t sagt:v26.5 .     # build the business image (must match IMAGE_NAME in .env)
docker compose up -d                                # start langgraph-api + PostgreSQL + Redis
docker compose logs -f                              # view logs
# docker compose down                               # stop
```

**Option 3: Standalone** (with separate PostgreSQL and Redis)

```bash
# set DATABASE_URI and REDIS_URI in .env
docker run -d --rm --name sagt --env-file .env -p 2024:8000 sagt:v26.5
docker logs -f sagt
```



### 4. Deploy Langfuse (optional)

```bash
# on a separate instance
cd sagt-langfuse
docker compose up -d                # http://<langfuse-host>:3000 — create an org and project, then generate keys
```

Enable it in `sagt_agent/.env`:

```bash
LANGFUSE_ENABLED=true
LANGFUSE_PUBLIC_KEY=pk-lf-xxx
LANGFUSE_SECRET_KEY=sk-lf-xxx
LANGFUSE_BASE_URL=http://<langfuse-private-ip>:3000
```



### 5. Initialise data and debug

```bash
cd sagt_client
uv sync

cd store_client
uv run sagt_demo_init.py              # write demo data
uv run sagt_store_test.py             # inspect Store

cd ../agent_client
uv run sagt_agent_test.py chat        # chat suggestion
uv run sagt_agent_test.py profile     # customer profile (triggers an interrupt)
uv run sagt_agent_test.py get_interrupt
uv run sagt_agent_test.py resume_interrupt                # confirm
# uv run sagt_agent_test.py resume_confirmed discard      # discard
# uv run sagt_agent_test.py resume_confirmed recreate     # regenerate
uv run sagt_agent_test.py schedule    # schedule suggestion
```



### 6. Start the admin console and sidebar

```bash
cd sagt_admin && uv sync && uv run sagt_admin_app.py        # http://localhost:5000
cd sagt_sidebar && uv sync && uv run sagt_sidebar_app.py    # http://localhost:8000/sagt_web/login.html
```



## Problems Encountered and Solutions



### 1. Docker image pulls blocked on a mainland China server

The server is in Hangzhou, where Docker Hub is not directly reachable. `daemon.json` listed three public mirrors that were tried in turn, and one had stopped working, so `docker pull` hung at `Waiting` / `Retrying` for long periods. I requested each mirror's `/v2/` endpoint with `curl` and filtered usable ones by status code (401 = available, 000 = unreachable), then pulled explicitly with the mirror prefix and `docker tag`ged the images back to their standard names. For the large langgraph-api base image I used a `nohup` background loop that retried automatically. Next step: use a cloud provider's private registry or pre-exported offline image packages.

### 2. Client authentication failure ("failed to get token")

The agent service uses custom auth, and the client exchanges a username and password for a token. The cause turned out to be that the credentials in `sagt_client/.env` did not match `DEMO_USER_ID` / `DEMO_USER_PASSWORD` in `sagt_agent/.env`; once aligned, auth succeeded. I also corrected the sales associate ID that owned the demo data — otherwise the data was written into another associate's namespace and neither the sidebar nor the admin console could find it. Next step: share base configuration across modules and run an auth self-check at startup.

### 3. LangSmith tracing and Studio version limits

The LangSmith account is in the APAC region, while the SDK reports to the US region by default, so `LANGSMITH_ENDPOINT` must be set explicitly; `.env` is only loaded at startup, so changes need a restart. Studio's "API key missing" message was actually triggered by `LANGSMITH_TRACING=false`, and "Studio tracing requires langgraph-api ≥ 0.11" came from the dependency being pinned at 0.6.9. To keep compatibility I did not upgrade, and viewed traces in the LangSmith console and self-hosted Langfuse instead.

### 4. Running the sidebar outside WeCom

In production the sidebar relies on the WeCom JS-SDK to get the current chat customer's `external_id`. With WeCom unavailable, I substituted a configured demo customer ID for that context so the sidebar runs standalone in a browser, and verified all five tasks and the review flow end to end. Next step: abstract the chat context into a swappable provider with adapters for WeCom, browser debugging and other IM channels.

### 5. Memory limits on a 2 vCPU / 4 GiB server

The server was also running Milvus containers from another project, and the remote development environment had a leftover extension host process (~1 GB). After stopping the old containers, setting their restart policy to `no` and clearing the leftover process, memory in use fell from 1.8 GB to 1.2 GB. I then worked with a single editor window and multiple terminals for the modules, avoiding the extra ~500 MB each window costs. Langfuse, being resource-heavy because of ClickHouse and other components, was deployed on a separate 4 vCPU / 8 GiB instance. Next step: set container memory limits and configure swap to prevent OOM.

### 6. Secret management

The upstream code tracked `.env` in version control, and `.env.example` still contained a real corporate ID. For release I used a fresh commit history, added `.env` to `.gitignore`, replaced sensitive values in the example files with placeholders, and scanned for key prefixes with `grep` before committing to make sure no secrets were checked in.

## About

A LangGraph multi-agent system for retail sales: intent detection routes to 6 subgraphs (customer profile / customer tags / chat suggestion / customer service suggestion / schedule suggestion / free conversation), Pydantic structured output, Store long-term memory for customer profiles and orders, and interrupt-based human-in-the-loop review before writing and syncing to WeCom. Deployed with Docker Compose (langgraph-api + PostgreSQL + Redis), with self-hosted Langfuse for observability.
