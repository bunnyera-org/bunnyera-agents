# BunnyEra Agents

BunnyEra AI Company OS 的 AI 员工体系层：定义部门、角色、职责边界与任务协作契约。

本仓库是**定义层（definition layer）**，只存放组织结构与角色规格；角色的提示词正文与运行时实现在 [`bunnyera-ai`](https://github.com/bunnyera-org/bunnyera-ai)。

## Status

| 项 | 状态 |
| --- | --- |
| 仓库定位 | 架构与角色定义（public，对外可读） |
| 执行角色 | 已定义 5 个（leader / planner / coder / executor / reviewer） |
| 部门角色 | 已定义 7 个（见 `departments/`） |
| 目标规模 | 12 个 AI 部门、144 个角色 —— 规划中，按部门逐步补齐 |

> 已定义的 7 个部门角色与 5 个执行角色均为**当前真实落地**内容；12 部门 / 144 角色是路线图目标，未落地部分不在此仓库虚列。

## Architecture

```text
BunnyEra Console          控制中心，创建任务
        |
BunnyEra AI               智能层：提示词、模型路由、运行时
        |
BunnyEra Agents           本仓库：部门 / 角色 / 职责 / 协作契约
        |
BunnyEra Claw             执行引擎
```

## Repository Layout

| 路径 | 内容 |
| --- | --- |
| `departments/` | 部门型角色定义（每个部门一个 YAML） |
| `roles/` | 执行型角色定义（编排链路上的角色） |
| `docs/architecture.md` | 分层架构、角色规格字段、协作流程 |
| `schemas/` | 角色定义 JSON Schema |

## Defined Departments

| 部门角色 | ID | 提示词正文位置 |
| --- | --- | --- |
| AI CEO | `ai-ceo` | `bunnyera-ai/prompts/company/ai-ceo.md` |
| Product Selection Agent | `product-selection` | `bunnyera-ai/prompts/company/product-selection-agent.md` |
| Listing Agent | `listing` | `bunnyera-ai/prompts/company/listing-agent.md` |
| Marketing Agent | `marketing` | `bunnyera-ai/prompts/company/marketing-agent.md` |
| Customer Service Agent | `customer-service` | `bunnyera-ai/prompts/company/customer-service-agent.md` |
| Finance Agent | `finance` | `bunnyera-ai/prompts/company/finance-agent.md` |
| Risk Review Agent | `risk-review` | `bunnyera-ai/prompts/security/risk-review.md` |

## Defined Execution Roles

`leader` → `planner` → `coder` / `executor` → `reviewer`，定义文件位于 `roles/`，运行时实现在 `bunnyera-ai/agents/`。

## Roadmap

1. 补齐剩余 5 个部门的角色定义，达成 12 部门骨架。
2. 每个部门展开为角色矩阵（岗位、输入、输出、可调用的工作流）。
3. 引入角色间协作契约与升级路径（谁向谁汇报、冲突如何仲裁）。

## Related Projects

- [bunnyera-ai](https://github.com/bunnyera-org/bunnyera-ai) — 智能层与运行时（public）
- `bunnyera-console` / `bunnyera-console-v2` — 控制中心（private）
- `bunnyera-claw` — 执行引擎（private）
- `bunnyera-workflow-engine` — 工作流引擎（private）

标注 `private` 的仓库当前不对公开访客开放。

## Security

请勿在本仓库存储任何凭据、API Key、生产数据或客户信息。安全漏洞请按[组织安全政策](https://github.com/bunnyera-org/.github/blob/main/SECURITY.md)私下报告，不要公开提交 issue。

## Contact

admin@bunnyera.com

## License

本仓库的文档与角色定义以 [MIT License](LICENSE) 发布。各实现仓的许可以其自身声明为准。
