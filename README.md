<div align="center">

# `>_ ETHAN LIU`

**Multi-Agent Systems · AI Application Engineering · Backend Development**

多智能体系统 · AI 应用工程 · 后端开发

*Building reliable agentic applications, one tested workflow at a time.*

[![Multi-Agent](https://img.shields.io/badge/FOCUS-MULTI--AGENT-238636?style=for-the-badge)](#-multi-agent-architecture)
[![GitHub](https://img.shields.io/badge/GITHUB-ETHANCLIU-161B22?style=for-the-badge&logo=github)](https://github.com/ethancliu)

</div>

---

### `$ whoami`

```yaml
name: Ethan Liu
focus: Multi-Agent Systems
direction: AI Application Backend Engineering
approach: practical, testable, observable
motto: "Live bravely"
```

I explore how to turn LLMs into reliable, controllable business applications through agent orchestration, retrieval, tools, and evaluation.

我关注如何把大模型能力转化为可靠、可控的业务系统，重点研究多 Agent 协作、检索、工具调用与工程化评测。

### `$ multi-agent architecture`

**Reference design / 多 Agent 参考架构（设计与学习目标，非已上线系统）**

```mermaid
flowchart TD
    U["User request / 用户请求"] --> S["Supervisor Agent<br/>规划 · 路由 · 委派"]
    S --> R["Research Agent<br/>Agentic RAG"]
    S --> X["Execution Agent<br/>MCP · Skills"]
    R --> V["Reviewer Agent<br/>核验 · 评测"]
    X --> V
    V --> D{"Acceptance criteria met?"}
    D -- "Yes" --> O["Final response / 结果"]
    D -- "No · retry budget available" --> S
    D -- "No · budget exhausted" --> F["Escalate or return partial result / 人工复核或部分结果"]
    R <--> M["Shared State · Context · Memory"]
    X <--> M
    S <--> M
    V <--> M
    R -.-> H["Harness · Runtime · Evals · Tracing"]
    X -.-> H
    V -.-> H
    classDef supervisor fill:#123524,stroke:#3fb950,color:#e6edf3;
    classDef agent fill:#172d45,stroke:#58a6ff,color:#e6edf3;
    classDef infra fill:#2b2040,stroke:#a371f7,color:#e6edf3;
    class S supervisor;
    class R,X,V agent;
    class M,H infra;
```

- **Orchestration / 编排：** specialization, delegation, routing, shared state, bounded loops.
- **Reliability / 可靠性：** validation, timeouts, retries, human approval, recovery and regression tests.
- **Observability / 可观测性：** tool-call traces, failure analysis, latency, tokens and task-level evaluation.

### `$ ls projects/`

Public project repositories / 公开项目仓库

| Project / 项目 | Scenario / 业务场景 |
| :--- | :--- |
| [Business Attribution Analysis](https://github.com/ethancliu/Business-Attribution-Analysis-System) | Multi-turn attribution, evidence collection and analysis reports / 多轮经营归因与报告 |
| [Contract Approval Review](https://github.com/ethancliu/Contract-approval-review-system) | Contract risk review and human approval support / 合同风险审查与人工审批辅助 |
| [E-commerce Risk Control](https://github.com/ethancliu/E-commerce-Risk-Control-System) | Real-time risk identification, rules and human review / 风险识别、规则判断与人工复核 |
| [E-commerce Operations Assistant](https://github.com/ethancliu/E-commerce-Operations-Assistant) | Product diagnosis, creative planning and operations review / 商品诊断、内容策划与运营复盘 |

These are public repositories; their individual READMEs and code are the source of truth for implementation status. / 以上为公开仓库，具体实现进度以各仓库源码和说明为准，不代表生产部署。

**Course & personal practice / 课程与个人实践**

- **RAG Knowledge Assistant:** document parsing, hybrid retrieval, reranking and retrieval evaluation. / 文档解析、混合检索、重排序与召回评测。
- **Text-to-SQL:** schema linking, SQL generation, validation and correction. / 自然语言问数、Schema Linking、SQL 校验与修正。
- **YAML Workflow Engine:** deterministic orchestration, tool calls and pause/resume. / 确定性工作流编排、工具调用与暂停恢复。

### `$ cat tech_stack`

**Hands-on practice / 实践技术**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![Milvus](https://img.shields.io/badge/Milvus-00A1EA?style=flat-square)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)

**Current learning & research / 当前进阶方向**

| Layer | Focus |
| :--- | :--- |
| Agent systems | Multi-Agent Systems · Agent Orchestration |
| Knowledge | Agentic RAG · Context Engineering · Memory |
| Execution | MCP · Skills · Harness Engineering |
| Infrastructure | Agent Runtime · LLMOps · model gateway |
| Quality | Agent Evals · tracing · failure recovery · testing |
| Backend | Python · FastAPI · Java · data persistence |

### `$ cat roadmap.md`

- [ ] Build a reproducible supervisor-and-worker multi-agent prototype / 多 Agent 协作原型
- [ ] Add retrieval, shared state and context budgets / 检索、共享状态与上下文管理
- [ ] Register MCP tools and skills with permission checks / MCP 工具与 Skills
- [ ] Implement runtime checkpoints and bounded recovery / 运行时持久化与故障恢复
- [ ] Create an evaluation dataset, failure traces and regression suite / 评测集、失败日志与回归测试

### `$ git activity`

[![GitHub Stats](https://github-readme-stats.vercel.app/api?username=ethancliu&show_icons=true&theme=github_dark&hide_border=true)](https://github.com/ethancliu?tab=overview)

[View live GitHub contribution history / 查看实时贡献记录](https://github.com/ethancliu?tab=overview#js-contribution-activity)

[Explore repositories / 浏览全部仓库](https://github.com/ethancliu?tab=repositories)

---

<div align="center">

`> live bravely | build carefully | keep learning_`

</div>
