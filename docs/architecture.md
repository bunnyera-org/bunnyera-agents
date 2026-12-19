# BunnyEra Agents — 架构说明

本仓库是 BunnyEra AI Company OS 的**定义层**，负责描述"公司里有哪些部门、哪些角色、各自负责什么、彼此如何交接"。它不包含可执行代码，也不承载提示词正文。

## 一、分层职责

| 层 | 归属仓库 | 职责 |
| --- | --- | --- |
| 控制层 | `bunnyera-console` / `bunnyera-console-v2`（private） | 创建任务、查看结果、人工介入 |
| 智能层 | [bunnyera-ai](https://github.com/bunnyera-org/bunnyera-ai)（public） | 提示词正文、模型路由、运行时、agent 实现文件 |
| 定义层 | 本仓库 | 部门与角色的职责边界、输入输出契约、协作顺序 |
| 执行层 | `bunnyera-claw`（private） | 实际动作执行与运行时调度 |
| 安全层 | `bunnyera-security`（private） | 风险规则与安全基线 |

一句话：**本仓库说"谁负责什么"，`bunnyera-ai` 说"具体怎么做"，`bunnyera-claw` 负责"真正去做"。**

## 二、两类角色

### 1. 部门角色（department）

面向业务的职能岗位，对应真实业务链路。定义于 `departments/`，每个部门一个 YAML。

已定义 7 个：`ai-ceo`、`product-selection`、`listing`、`marketing`、`customer-service`、`finance`、`risk-review`。

### 2. 执行角色（execution）

面向任务的编排链路，与具体业务无关，任何部门任务都复用同一套链路。定义于 `roles/`。

```text
leader  →  planner  →  coder / executor  →  reviewer
（定标准）  （拆步骤）   （产出 / 执行）      （校验）
```

| 角色 | 定位 | 输入 | 输出 |
| --- | --- | --- | --- |
| `leader` | 对整体结果负责，定义验收标准 | 用户任务 | 任务分类、验收标准 |
| `planner` | 拆解为可执行步骤 | 验收标准 | 步骤计划、交付物清单 |
| `coder` | 产出代码、脚本、结构化配置 | 步骤计划 | 可执行产物 |
| `executor` | 执行动作并回报结果 | 可执行产物 | 执行结果、异常 |
| `reviewer` | 按验收标准校验 | 产物 + 标准 | 通过 / 打回意见 |

## 三、角色定义字段

字段规范见 `schemas/agent.schema.json`，核心字段：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `id` | 是 | 全局唯一标识，小写短横线命名 |
| `name` | 是 | 展示名称 |
| `type` | 是 | `department` 或 `execution` |
| `status` | 是 | `defined` / `planned` / `deprecated` |
| `mission` | 是 | 一句话职责 |
| `responsibilities` | 是 | 职责清单 |
| `inputs` / `outputs` | 是 | 交接契约，用于判断能否串联 |
| `source_of_truth` | 是 | 提示词正文或运行时实现的权威位置 |

## 四、协作原则

1. **单一归属**：一个职责只属于一个角色，避免两个部门争同一件事。
2. **契约先行**：角色之间只通过 `inputs` / `outputs` 交接，不直接读对方的内部状态。
3. **前置拦截**：涉及钱、账号、合规文案的动作，必须经 `risk-review` 给出结论后才可执行。
4. **权威唯一**：同一份行为定义只允许存在于 `source_of_truth` 指向的位置，本仓库不复制正文，避免双份漂移。
5. **不虚列**：未落地的角色不进 `departments/`，只在 README 的 Roadmap 中描述。

## 五、扩展方式

新增一个部门角色：

1. 在 `departments/` 新增 `<id>.yaml`，按 `schemas/agent.schema.json` 填字段；
2. 在 `bunnyera-ai` 对应位置补齐提示词正文，并在 `source_of_truth` 指向它；
3. 更新 README 的 Defined Departments 表；
4. 若该部门需要接入任务链路，说明它在 `leader → planner → ...` 中的接入点。

## 六、当前规模

| 项 | 数量 | 说明 |
| --- | --- | --- |
| 部门角色 | 7 | 已落地 |
| 执行角色 | 5 | 已落地 |
| 目标 | 12 部门 / 144 角色 | 路线图，按部门逐步展开 |
