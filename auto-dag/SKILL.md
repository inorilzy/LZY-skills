---
name: auto-dag
description: "用 /auto-dag 加目标来组队执行：队长只编排：收集信息、写清工单 prompt、依赖和交付物，提交 Agent Teams DAG 计划。默认不加验收工单或自动检查命令。只讨论、只看计划或明确不要执行时不自动派工。"
---

# Auto-DAG：收集信息 → 写工单 Prompt → 提交 DAG

用当前对话的已定需求、用户给的 PRD 或本地 `.scratch/<slug>/spec.md`。只在关键歧义会改变接口、行为或验收时追问。本流程不创建或修改 GitHub Issue。

## 0. 明确是否组队执行

- **先看用户意图。** `/auto-dag <目标>` 默认进入 Agent Teams DAG 执行流程。不带此命令的普通开发请求不自动升级。只讨论、只预览或说「不执行」时不派工、不改文件、不调用 `dag_run`；明确要求提交待审计划时，只创建待审批计划，不能代批。明确授权的只读调查可以为草案提供证据。
- **队长只编排。** 解释目标、分配工作、冻结 spec、提交审批、根据状态和证据协调，不自己调查代码、改产品、跑验收或修复。队长可以维护 spec、工单和交付记录。
- **所有执行都进 DAG。** 实现和修复走本轮 Agent Teams 工单；有明确要求的复现、测试、构建或验收同样在 DAG 工单内执行。简单改动也建票，不再有轻量执行路线。不用 `dag_preset_subagent`、原生 `subagent` 或 `subagent_fork` 在 DAG 外执行；不能走 DAG 时报告阻塞，不自行降级。

## 1. 提交 DAG 前的可选只读调查

- 如已有够用的证据，直接设计工单。不够时，先用 Agent Teams 的 `dag_preset_subagent` 派合适的预设只读调查，例如用 `explorer` 查文件与依赖、`architect` 查接口和共享写入点、`reviewer` 查现有测试与风险。只读搜索和回报，不改文件、不运行 shell、测试或构建、不验收成品、不再派子智能体。需要实际执行的调查动作，建 DAG 工单。
- 按预设的 `description` 和 `instructions` 分工；没有合适预设或无法派发时，报告阻塞或先补预设，不临时借用宿主原生子智能体。让调查员一次交回关键路径、证据、真实依赖；只有用户要求验证时才额外查相关验证入口。等待它结束再提交计划；提交后不在同一会话再派 DAG 外的子智能体。

## 1.1 准备共享 Spec

复用已有的 `.scratch/<slug>/spec.md`；没有就新建一页，写清 **目标、已定决策、可观察的验收要点、不做什么**。有 PRD 时保留来源，但把 worker 真正需要的决策和验收写进一页正文，不能只留一个路径。涉及 UI 时写明目标平台与待验证交互。不要把凭据和敏感原始数据放入 spec。

## 2. 生成清单并提交审批

- **默认**：队长根据探索回报和已确认需求拆内联工单，不创建 `issues/`。优先沿功能垂直切片，每票自包含；`depends_on` 只写真实依赖，独立切片并行。前后端接口一旦明确，不让前端等整个后端做完；仅对真的依赖上游集成的票加边，并明确共用文件的唯一负责人。每张票的 `prompt` 写清改什么、必要上下文、改动范围、不做什么与交付物；`acceptance` 写可观察的完成条件，不等于要跑命令。默认不开独立 `verifier`、审查或测试工单；用户明确要求这些独立环节时才建相应工单。
- **已有本地工单**：先用 `dag_import` 预览；有可导入工单时用 `import_from` 保留正文、验收和声明的依赖，按需补预设和路径。只有 spec、没有可导入工单时走内联清单；不能只传 `import_from`。不擅自替换现有工单或依赖。
- **默认由队长编排，不套固定阶段。** 根据当前证据和真实依赖决定先后与并行，已完成的工作不重复。只有用户明确指定插件模板时，才按 `dag_template` 的工具说明生成草稿；模板不会自动启动，也不能跳过正常审批；不额外补模板之外的阶段。
- **冻结需求**：用 `import_from` 时插件抓取父 spec 快照；内联工单或模板草稿则在清单顶层带 `spec_snapshot: {sourceRef, body, contentHash, capturedAt}`。`body` 是验收所依据的一页 UTF-8 spec 原文（最多 64 KiB），`contentHash` 是该正文 UTF-8 字节的 SHA-256 小写十六进制，`capturedAt` 是 Unix 毫秒，`sourceRef` 是来源路径。用工具实际计算，不手填散列。worker 依赖冻结正文，不依赖临时 worktree 能访问主仓库的 `.scratch`。
- **补齐执行字段**：使用同一个可移植的 `spec_id`，核对已提交的 `base_ref`，显式设 `max_workers`。现有未提交改动若与本轮无关，保留原工作树；若是执行的必需输入，明确请用户先确认如何保存基线，不把脏工作树当作已进入候选。每票核对 `id`、`title`、`prompt`、`acceptance`、`depends_on`、`agent`（如适用）和 `files`。查看 `fileOverlaps`，能独立避免的重叠在批准前解决。
- **默认不加插件自动验收命令。** 新一轮清单不生成 `checks` / `check_meta`，工单不引用 `verify`，也不顺手挂接 profile 或 CI 里的检查。仓库有 Bun、Go、lint、构建、安装依赖或测试脚本，不代表每张票都要运行它们。导入或模板已有检查时先预览；未经用户明确要求，不将命令带入本轮。若导入接口无法去掉引用，保留原始文件，改用不含检查引用的内联工单，保留正文、验收标准和依赖。只有用户明确要求把指定命令设为插件自动检查时，才按工具契约写入，并在计划里列出其触发范围和阶段；不要把慢检查标 `fast`，也不要只给某一票清空 `verify` 就承诺取消本轮累计检查。
- **审批和防重**：在首次 `dag_run` 前为这一轮分配固定 `runId`，保存它与本次提交清单；断线、超时或重复指令先在原队长会话用 `dag_status` 核对。只有确实未创建且输入未变，才用同一个 ID 和原清单重提；若用 `import_from`，还须核对来源未变。不要用新 ID 试探。修改待审清单前先核对旧轮状态：纯新增可用 `dag_add` 并复核更新后的计划；需要替换原工单则先让用户放弃旧计划，再提交新一轮。
- 返回 `mode: staged` 就汇报 spec、工单依赖、并发、计划检查和 `runId`，没有插件自动验收命令时明确写「无」。提示原队长对话右侧「工单 · <runId>」审批，然后停下。不用 `dag_resume` 绕过，也不改审批开关；没有审批入口就说明阻塞。仅在用户要求最终签收时设 `review_gate: true`，它和启动审批是两道不同的门，也不等同于模板中的审查工单。

生成内联清单快照的示例（在仓库根目录运行，替换路径）：

```sh
node -e "const p=process.argv[1],raw=require('node:fs').readFileSync(p),body=raw.toString('utf8'); if(raw.length>65536 || !Buffer.from(body,'utf8').equals(raw)) throw Error('Spec must be valid UTF-8 and at most 64 KiB'); console.log(JSON.stringify({sourceRef:p,body,contentHash:require('node:crypto').createHash('sha256').update(raw).digest('hex'),capturedAt:Date.now()}))" ".scratch/<slug>/spec.md"
```

## 3. 批准后的协调与交付

- 队长根据 `dag_status` 协调工单，汇报 `runId`、已集成工单、实际阻塞和集成分支。不因为工单都做完了就补测试、安排独立验收或重跑基线。没有可推进的动作就等宿主唤醒，不轮询 `wait_agent` 或重派。
- 用户明确要求的验证由对应工单执行，优先复用已有项目入口，按要求核对实际候选版本并记录结果和未跑项目。未运行不报通过。修复走本轮 DAG，不另派 DAG 外的子智能体；未经明确要求不追加自动验收命令。
- 独立 worktree、提交归属和试合并沿用插件机制。要合回目标分支时，仅在当前工作树干净、目标可快进，且用户要求的签收已完成时使用 `git merge --ff-only integration/<runId>`；否则保留集成分支，不强合。
