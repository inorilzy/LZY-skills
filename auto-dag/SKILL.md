---
name: auto-dag
description: "用户说 /auto-dag 或明确要求按已定需求自动拆票执行时使用。先判断直接实现、预设子智能体还是 dsh-agent-teams，再按需提交审批、集成和验收。讨论、否定或仅查看计划不启动。分阶段模板仅在用户明确选择时使用。"
---

# Auto-DAG：讨论 → 一页 Spec → 按需派工 → 验收交付

用当前对话的已定需求、用户给的 PRD 或本地 `.scratch/<slug>/spec.md`。只在关键歧义会改变接口、行为或验收时追问。本流程不创建或修改 GitHub Issue。

## 0. 先选执行方式

- 单个小改动、没有隔离或独立验收要求：队长直接做，按仓库的 AGENTS.md 验证。
- 可独立交付、不需要在上游集成后才启动、也不需要独立 worktree：优先用 `dag_preset_subagent` 委派。例如 `explorer` 查代码、`reviewer` 审查 diff、`verifier` 实测验收、`debugger` 定位并修复。按已配置预设的 description 选角色，instructions 由插件传给子智能体；只读角色不得改生产代码。同一工作区不要并行派人改同一处。
- 需要等待上游集成、隔离 worktree、独立验收后才能集成，或用户明确要求分阶段运行：用 `dsh-agent-teams` 的 DAG。即使只有两张票，也不因此跳过。单纯提到「Agent Teams」、询问用法或明确说不用，不是启动授权；只看计划就只返回草稿，不调用 `dag_run`。

## 1. 准备共享 Spec

复用已有的 `.scratch/<slug>/spec.md`；没有就新建一页，写清 **目标、已定决策、可观察的验收要点、不做什么**。有 PRD 时保留来源，但把 worker 真正需要的决策和验收写进一页正文，不能只留一个路径。涉及 UI 时写明目标平台与待验证交互。不要把凭据和敏感原始数据放入 spec。

## 2. 生成清单并提交审批

- **默认**：队长读仓库后直接拆内联工单，不创建 `issues/`。优先沿功能垂直切片，每票自包含；`depends_on` 只写真实依赖，独立切片并行。只有多个下游确实共用一个新契约或同一个注册文件时，才拆独立的架构票或收口票。
- **已有本地工单**：先用 `dag_import` 预览；有可导入工单时用 `import_from` 保留正文、验收和声明的依赖，按需补预设、路径和检查。只有 spec、没有可导入工单时走内联清单；不能只传 `import_from`。不擅自替换现有工单或依赖。
- **可选模板**：只有用户明确选了 `feature`（设计→实现→验收→审查）、`fix`（复现→修复→回归）或 `refactor`（基线→分批修改→全量验证）才用 `dag_template`。传同一个 `spec_id` 和用户目标；重构另传 1–8 个互不重复、按顺序执行的具体 `batches`。保留阶段依赖和阶段记录，按需补预设及仓库验收命令；模板不替代已有工单，也不会自己启动。只有用户要求执行，才把补全后的清单交给 `dag_run`。
- **冻结需求**：用 `import_from` 时插件抓取父 spec 快照；内联工单或模板草稿则在清单顶层带 `spec_snapshot: {sourceRef, body, contentHash, capturedAt}`。`body` 是验收所依据的一页 UTF-8 spec 原文（最多 64 KiB），`contentHash` 是该正文 UTF-8 字节的 SHA-256 小写十六进制，`capturedAt` 是 Unix 毫秒，`sourceRef` 是来源路径。用工具实际计算，不手填散列。worker 依赖冻结正文，不依赖临时 worktree 能访问主仓库的 `.scratch`。
- **补齐执行字段**：使用同一个可移植的 `spec_id`，核对目标 `base_ref`，显式设 `max_workers`。每票核对 `id`、`title`、`prompt`、`acceptance`、`depends_on`、`agent`（如适用）、`files` 和 `verify`。从仓库实有脚本或 CI 找检查，只有确实快速的检查才标 `fast`；查看 `fileOverlaps`，能独立避免的重叠在批准前解决。
- **审批和防重**：在首次 `dag_run` 前为这一轮分配固定 `runId`，保存它与本次提交清单；断线、超时或重复指令先在原队长会话用 `dag_status` 核对。只有确实未创建且输入未变，才用同一个 ID 和原清单重提；若用 `import_from`，还须核对来源未变。不要用新 ID 试探。修改待审清单前先核对旧轮状态：纯新增可用 `dag_add` 并复核更新后的计划；需要替换原工单则先让用户放弃旧计划，再提交新一轮。
- 返回 `mode: staged` 就汇报 spec、工单依赖、并发、计划检查和 `runId`，提示原队长对话右侧「工单 · <runId>」审批，然后停下。不用 `dag_resume` 绕过，也不改审批开关；没有审批入口就说明阻塞。仅在用户要求最终签收时设 `review_gate: true`，它和启动审批是两道不同的门，也不等同于模板中的审查工单。

生成内联清单快照的示例（在仓库根目录运行，替换路径）：

```sh
node -e "const p=process.argv[1],raw=require('node:fs').readFileSync(p),body=raw.toString('utf8'); if(raw.length>65536 || !Buffer.from(body,'utf8').equals(raw)) throw Error('Spec must be valid UTF-8 and at most 64 KiB'); console.log(JSON.stringify({sourceRef:p,body,contentHash:require('node:crypto').createHash('sha256').update(raw).digest('hex'),capturedAt:Date.now()}))" ".scratch/<slug>/spec.md"
```

## 3. 验收、签收与合回

1. 查 `dag_status`：所有工单已集成不代表最终验收已通过。先等要求的检查完成，核对 `integration/<runId>` 的候选提交。开启最终签收时，用同一个候选提交提供验收证据，等所有者批准，不替代用户审批；修复导致候选提交变化时重新签收。
2. 队长核对实际行为。纯逻辑跑相关回归；插件调度至少按本轮风险选一个失败场景，例如上游失败时下游仍阻塞、或恢复后不重复派工，并检查状态和结果。UI 才用当前 OS 的浏览器或桌面工具实测、截图，并逐张检查；截图可放 `.scratch/<slug>/acceptance/`，用完清理临时进程。其他 OS 或缺失的宿主标为 `NOT RUN (deferred: <OS 或环境>)`，不把静态检查算作实测。
3. 发现问题不以通过交付。相同范围内的补修优先回到原运行，已有的阻塞票按状态重试，需要新增工作再用 `dag_add`；只使用已获准的验收命令，新增命令不得借追加绕过审批。修好后复测受影响场景。
4. 检查通过、所需签收完成，且当前工作树干净、目标分支可快进时，再 `git merge --ff-only integration/<runId>`；分叉或有未提交改动时保留集成分支，不强合。验收证据必须对应合回的版本。

## 4. 交付

给出 spec、`runId`、集成分支和合回状态、已集成的工单、实际检查与通过/失败/未运行结果。需要时附关键截图（最多 4 张）。预算、工单问答、产物登记只在这轮确有需要时启用，不纳入默认流程。
