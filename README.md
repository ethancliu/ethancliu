<div align="center">

<img src="assets/mission-control.svg" width="100%" alt="Ethan Liu — AI Mission Control: Multi-Agent Systems and AI Application Engineering" />

# Ethan Liu · AI Mission Control

**Multi-Agent Systems · AI Application Engineering · Backend Development**

多智能体系统 · AI 应用工程 · 后端开发

*Building reliable agentic applications, one tested workflow at a time.*

![Multi-Agent](https://img.shields.io/badge/FOCUS-MULTI--AGENT-0891b2?style=for-the-badge)
![Agentic RAG](https://img.shields.io/badge/RESEARCH-AGENTIC_RAG-7c3aed?style=for-the-badge)
[![GitHub](https://img.shields.io/badge/GITHUB-ETHANCLIU-161B22?style=for-the-badge&logo=github)](https://github.com/ethancliu)

</div>

I explore how to turn LLMs into reliable, controllable business applications through agent orchestration, retrieval, tools, and evaluation.

我关注如何把大模型能力转化为可靠、可控的业务系统，重点研究多 Agent 协作、检索、工具调用与工程化评测。

## Multi-Agent Architecture / 多智能体架构

**Multi-Agent Reference Architecture / 多 Agent 参考架构**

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
    classDef supervisor fill:#10384a,stroke:#22d3ee,color:#e6edf3;
    classDef agent fill:#122c45,stroke:#67e8f9,color:#e6edf3;
    classDef infra fill:#242640,stroke:#a78bfa,color:#e6edf3;
    class S supervisor;
    class R,X,V agent;
    class M,H infra;
```

- **Orchestration / 编排：** specialization, delegation, routing, shared state, bounded loops.
- **Reliability / 可靠性：** validation, timeouts, retries, human approval, recovery and regression tests.
- **Observability / 可观测性：** tool-call traces, failure analysis, latency, tokens and task-level evaluation.

## Featured Projects / 项目矩阵

<table>
<tr>
<td width="50%" valign="top">

### [Business Attribution Analysis](https://github.com/ethancliu/Business-Attribution-Analysis-System)

![Analysis](https://img.shields.io/badge/BUSINESS-ANALYTICS-0891b2?style=flat-square)

Multi-turn attribution, evidence collection and analytical reports.

多轮经营归因、证据收集与分析报告。

</td>
<td width="50%" valign="top">

### [Contract Approval Review](https://github.com/ethancliu/Contract-approval-review-system)

![Review](https://img.shields.io/badge/CONTRACT-REVIEW-7c3aed?style=flat-square)

Risk identification and human approval support.

合同风险审查与人工审批辅助。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [E-commerce Risk Control](https://github.com/ethancliu/E-commerce-Risk-Control-System)

![Risk](https://img.shields.io/badge/RISK-CONTROL-0e7490?style=flat-square)

Risk identification, decision rules and manual review.

风险识别、规则判断与人工复核。

</td>
<td width="50%" valign="top">

### [E-commerce Operations Assistant](https://github.com/ethancliu/E-commerce-Operations-Assistant)

![Operations](https://img.shields.io/badge/E--COMMERCE-OPERATIONS-9333ea?style=flat-square)

Product diagnosis, creative planning and operations review.

商品诊断、内容策划与经营复盘。

</td>
</tr>
</table>

Public repositories / 公开仓库。Implementation status is documented in each repository; no production deployment is implied. / 实现进度以各仓库源码和说明为准，不代表生产部署。

**Engineering Practice Projects / 工程实践项目**

- **RAG Knowledge Assistant:** document parsing, hybrid retrieval, reranking and retrieval evaluation. / 文档解析、混合检索、重排序与召回评测。
- **Text-to-SQL:** schema linking, SQL generation, validation and correction. / 自然语言问数、Schema Linking、SQL 校验与修正。
- **YAML Workflow Engine:** deterministic orchestration, tool calls and pause/resume. / 确定性工作流编排、工具调用与暂停恢复。

## Technical Focus / 技术方向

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

## Development Roadmap / 进阶路线

- [ ] Build a reproducible supervisor-and-worker multi-agent prototype / 多 Agent 协作原型
- [ ] Add retrieval, shared state and context budgets / 检索、共享状态与上下文管理
- [ ] Register MCP tools and skills with permission checks / MCP 工具与 Skills
- [ ] Implement runtime checkpoints and bounded recovery / 运行时持久化与故障恢复
- [ ] Create an evaluation dataset, failure traces and regression suite / 评测集、失败日志与回归测试

## Engineering Activity / 工程活动

<div align="center">

[![GitHub Stats](https://github-readme-stats.vercel.app/api?username=ethancliu&show_icons=true&theme=github_dark&hide_border=true)](https://github.com/ethancliu?tab=overview)

</div>

[View live GitHub contribution history / 查看实时贡献记录](https://github.com/ethancliu?tab=overview#js-contribution-activity)

[Explore repositories / 浏览全部仓库](https://github.com/ethancliu?tab=repositories)

---

<div align="center">

**Live bravely · Build carefully · Keep learning**

</div>
