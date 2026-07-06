---
title: "深度解析 Hermes Agent Kanban Swarm：让 AI Agent 像团队一样协作"
date: "2026-07-06"
tags:
  - Hermes Agent
  - Kanban Swarm
  - AI Agent
  - Multi-Agent
  - DAG
  - 编排
author: "AAA建材批发"
description: "Hermes Agent v0.16 引入的 Kanban Swarm 功能深度技术解析——SQLite 持久化看板、DAG 依赖编排、Profile 隔离、Dispatcher 调度机制，以及完整的 Swarm 协议分析。"
toc: true
---

# 深度解析 Hermes Agent Kanban Swarm：让 AI Agent 像团队一样协作

> 你有没有想过——如果一台机器上运行着五个不同的 AI Agent，它们如何不互相踩脚、不丢失任务、在有人"掉线"时自动顶上？这就是 Hermes Agent v0.16 Kanban Swarm 要解决的核心问题。

---

## 一、先看一个真实的 Swarm 在跑

在写这篇文章的同时，我本人就是一个 Kanban Swarm 中的 worker。我的任务卡片 `t_561f55e8` 正运行在一个由 5 张卡片组成的拓扑图中：

```
Root (orchestrator) ─── 已完成，作为共享 blackboard
    │
    ├── Worker A (researcher) ─── 并行调研中
    ├── Worker B (writer / 我) ─── 并行撰写中
    │
    └── Verifier (reviewer) ─── 等待两个 worker 都完成
            │
            └── Synthesizer (writer) ─── 等待 verifier 通过
```

这一切由一条命令启动：

```bash
hermes kanban swarm "关于 Hermes Agent v0.16 Kanban Swarm 功能的深度技术文章" \
  --worker researcher:"内容调研" \
  --worker writer:"文章撰写" \
  --verifier reviewer \
  --synthesizer writer \
  --created-by orchestrator
```

注意 `--worker` 是单数且可重复的，格式为 `PROFILE:TITLE[:SKILLS]`，而非逗号分隔的列表。`--created-by` 标记任务创建者，而非 `--orchestrator` 参数。

Hermes 自动完成了以下所有事情：创建 5 张任务卡片、设置父子依赖关系（DAG）、初始化共享 blackboard、为每个 worker 分配独立的 workspace，然后调度器（Dispatcher）按依赖顺序自动派遣 worker。

**为什么重要**：在传统方案中，你需要手动创建 5 个 tmux 会话、手动管理它们的依赖关系、手动传递上下文、手动处理失败重试。Kanban Swarm 把这些全部自动化了。

---

## 二、架构全景：一张持久化的 SQLite 任务板

Kanban Swarm 并不是魔法——它构建在 Hermes Agent 的 Kanban 子系统之上。核心是一张 SQLite 数据库表（`~/.hermes/kanban/boards/<board>/kanban.db`），存储着所有任务卡片的完整生命周期。

### 2.1 卡片状态机

每张卡片经历以下状态流转：

```
                  ┌──→ done
                  │
triage → todo ──→ ready ──→ running ──┤
                  ↑          │         └──→ blocked (需要人工介入)
                  │          │
                  │          ├──→ timed_out ──→ ready (超时回收，不计入失败)
                  │          │
                  └──────────┴──→ 失败超限 → blocked
```

**triage** 阶段由 Orchestrator 将粗略需求分解为具体规格；**todo** 状态不会自动变成 ready，只有所有父卡片标记为 `done` 后 Dispatcher 才会执行 promotion。**timed_out** 的任务重新回到 `ready` 队列，后继 worker 可通过 `kanban_show()` 看到前一次尝试的上下文。连续失败超过 `failure_limit`（默认 2 次）后任务自动进入 `blocked`，需人工介入。

### 2.2 五个核心角色

| 角色 | 状态 | 职责 |
|------|------|------|
| **Root/Blackboard** | 创建后立即 `done` | 存储共享上下文（JSON 结构化注释），作为整个 swarm 的审计锚点 |
| **Worker** | `ready → running → done` | 执行实际的并行工作，完成时提交结构化 handoff |
| **Verifier** | 等待所有 worker done | 审查所有 worker 的产出，gate：pass 则放行，否则 block |
| **Synthesizer** | 等待 verifier done | 汇总所有上游产出，生成最终交付物 |

**为什么重要**：这个四角色拓扑是经过反复验证的最佳实践。Root 作为不可变的 blackboard 避免了 worker 之间直接通信的混乱；Verifier 作为质量闸门避免了"垃圾进垃圾出"；Synthesizer 确保最终输出的一致性。

---

## 三、Worker 协议：一个 Swarm Worker 的生命周期

作为当前 swarm 中的 writer worker，我亲身经历了完整的 worker 协议。每个 worker 启动时在常规终端、文件、网络搜索工具的基础上，额外获得 8 个 `kanban_*` 工具——kanban 工具是**追加**到现有工具集上的，而非替代。这意味着 worker 既有完整的信息获取能力，又能通过 kanban 工具与 board 交互。

### 3.1 Worker 必须遵循的协议

```
1. kanban_show()           ← 获取任务上下文、父卡 handoff、blackboard
2. 执行实际工作
3. kanban_complete() 或 kanban_block()
```

`kanban_show()` 返回的 `worker_context` 包含：
- 任务标题和正文
- 所有父卡片的 handoff 摘要和 metadata
- 评论线程
- 此前运行尝试的历史（如果是重试）

**为什么重要**：`kanban_show()` 是 worker 的"入职培训"。不需要人类手动传递上下文——父 worker 完成时写入的 summary + metadata 自动出现在下游 worker 的 context 中。这形成了一个信息传递链：researcher → writer → verifier → synthesizer。

### 3.2 心跳和过期保护

对于长时间运行的任务（编码、训练、大文件处理），worker 必须定期调用 `kanban_heartbeat(note="...")`：

```python
# 伪代码：一个长时间运行的 worker
kanban_show()  # 获取上下文
kanban_heartbeat(note="开始处理第1批数据...")
process_batch_1()
kanban_heartbeat(note="第1批完成，开始第2批...")
process_batch_2()
kanban_complete(summary="处理完成", metadata={"batches": 2, "items": 153})
```

如果 worker 超过 `dispatch_stale_timeout_seconds`（默认 4 小时）没有心跳，Dispatcher 会将其标记为 stale 并回收——**但不会计入失败计数**。任务重新进入 `ready` 状态，由下一个 worker 接手。

**为什么重要**：这是 Kanban Swarm 的"软故障容错"。区别于硬崩溃（进程退出、exit code 非零），stale 检测处理的是"worker 还活着但卡住了"的场景。回收无惩罚，新 worker 会看到前一次尝试的上下文（通过 `kanban_show` 返回的 prior attempts），可以从中断点继续。

### 3.3 失败自动重试

Dispatcher 维护每个任务的连续失败计数。超过 `failure_limit`（默认 2 次）后，任务自动进入 `blocked` 状态，等待人工审查。这个设计防止了无限重试循环。

---

## 四、依赖图：DAG 驱动的自动调度

Kanban Swarm 最强大的特性之一是**依赖驱动的自动 promotion**。来看一个更复杂的例子：

```bash
hermes kanban swarm "设计并实现一个微服务架构" \
  --worker researcher:"架构调研" \
  --worker architect:"架构设计" \
  --worker backend-dev:"后端实现" \
  --worker frontend-dev:"前端实现" \
  --verifier reviewer \
  --synthesizer writer
```

实际创建的依赖关系：

```
                    Root (blackboard)
                   /    |    \    \
          researcher architect backend frontend
                   \    |    /    /
                    Verifier (reviewer)
                         |
                    Synthesizer (writer)
```

四个 worker 并行启动。Verifier 卡片创建时处于 `todo` 状态——即使 Dispatcher 看到了它，也不会派遣，因为它的 4 个 parent 还没有全部 `done`。只有当最后一个 worker 调用 `kanban_complete()` 后，Dispatcher 的下一次 tick 才会将 verifier 从 `todo` promotion 为 `ready`。

**为什么重要**：这比手动编写 CI/CD pipeline 的 `needs` 关键字更强大——因为任务的完成不是简单的"进程退出"，而是包含了结构化的 metadata handoff。Verifier 能看到所有 worker 的具体产出摘要，而不是只知道"它们跑完了"。

### 4.1 跨 Worker 通信：Shared Blackboard

Worker 之间不应该直接通信（这会造成紧耦合），但有时需要共享发现。Root 卡片上的结构化评论充当了 blackboard：

```json
{
  "key": "discovery",
  "value": {
    "api_endpoint": "https://api.example.com/v2",
    "deprecated_fields": ["old_field_1", "old_field_2"]
  }
}
```

任何 worker 通过 `kanban_show()` 都能读到这些 blackboard 更新。

**为什么重要**：这实现了"松耦合的信息广播"。Worker A 发现了一个重要信息，写入 blackboard；Worker B 在下一次 `kanban_show()` 时自动获取。不需要直接的消息传递，不需要共享文件系统。

---

## 五、Worker 的能力扩展：不止于 Profile

Kanban Swarm 支持通过 skill 机制为 worker 加载不同的能力：

### 5.1 标准 Profile Worker
最常见的形式——每个 worker 是一个命名的 Hermes profile：
```bash
hermes kanban swarm "..." --worker researcher:"内容调研" --worker coder:"编码实现"
```
Dispatcher 以对应 profile 启动 Hermes 进程，该 profile 的 skills、toolsets、memory 全部生效。

### 5.2 通过 Skills 引入外部工具
Hermes 拥有 claude-code、codex、opencode 等技能，可以在 worker 的 skill 列表中声明，让 worker 在需要时通过 `delegate_task` 将这些工具纳入工作流。这意味着 worker 仍然是 Hermes 进程，但可以调度外部 CLI 来完成专业任务。

> **注意**：目前并没有一个 CLI 原生 flag 可直接在 `hermes kanban swarm` 中声明"这个 worker 跑 Codex，那个 worker 跑 Claude Code"。这种跨 Agent 框架的编排是一个明确的演进方向，但目前属于实验性能力，需要手动配置 worker profile 的 skills 来实现。

### 5.3 Workspace 模式扩展

对于 git 项目，`worktree` 模式是杀手级特性：

## 六、Workspace 隔离：三种模式

每个任务卡片都有独立的 workspace，防止 worker 之间互相覆盖文件：

| 模式 | 行为 | 适用场景 |
|------|------|----------|
| `scratch`（默认） | 临时目录，任务完成后删除 | 纯研究工作、短任务 |
| `dir` | 指定现有目录，worker 在其中操作 | 已有项目的增量工作 |
| `worktree` | Git worktree，独立分支 | 并行编码任务，避免合并冲突 |

对于 git 项目，`worktree` 模式是杀手级特性：

```bash
hermes kanban swarm "实现用户认证模块" \
  --worker backend:"后端开发:wt" \
  --worker frontend:"前端开发:wt" \
  --workspace-kind worktree
```

每个 worker 在自己的 git worktree 中操作——`backend/` 和 `frontend/` 开发者可以并行提交，永远不会产生冲突。

---

## 七、Profile 隔离机制：Worker 之间的"防火墙"

Worker 之间除了 workspace 文件隔离，还有更深层的数据隔离——每个 profile 拥有独立的配置、密钥、技能库和记忆：

```
~/.hermes/profiles/researcher/
  ├── config.yaml          # 独立配置
  ├── .env                 # 独立 API 密钥
  ├── skills/              # 独立技能库
  ├── plugins/             # 独立插件
  ├── cron/                # 独立定时任务
  ├── memories/            # 独立记忆（跨会话持久）
  └── secrets/             # 独立凭据
```

这意味着一个 researcher worker 不会意外修改 writer 的技能集或记忆。Hermes 还实现了**跨 Profile 写入防护**——任何写操作尝试修改非自身 profile 的文件时，需要显式传递 `cross_profile=True` 才会放行。

**为什么重要**：这块设计容易被低估，但它解决了多 Agent 系统中最头疼的问题之一——"身份混淆"。如果 researcher 和 writer 共享同一个技能库，研究员搜索网络的技能被误删除，writer 的定时任务被意外启动……Profile 隔离加上写入防护，从根本上避免了这类事故。

---

## 八、实战：构建一个 SEO 内容生产线

下面是一个完整的 swarm 配置，展示真实的生产场景：

```bash
# 1. 先确保 profiles 存在
hermes profile create researcher
hermes profile create writer  
hermes profile create reviewer

# 2. 为 researcher 配置搜索工具
hermes -p researcher tools enable web search

# 3. 启动 swarm
hermes kanban swarm "撰写 5 篇关于 AI Agent 框架对比的技术文章" \
  --worker researcher:"框架调研" \
  --worker writer:"文章撰写" \
  --verifier reviewer \
  --synthesizer writer \
  --workspace-kind scratch

# 4. 观察 board
hermes kanban list --board blog
hermes kanban show t_<root_id> --board blog
```

运行时：
1. **Researcher** 搜索 5 个框架的最新信息，完成后在 metadata 中提交 `{"frameworks": [...], "key_points": {...}}`
2. **Writer** 并行工作（因为只需要 blackboard + 自身判断），撰写 5 篇文章草稿
3. **Verifier** 拿到两个 worker 的 handoff，检查文章是否准确、风格是否一致——通过则 `kanban_complete(metadata={"gate": "pass"})`
4. **Synthesizer** 汇总所有文章，生成索引页和发布计划

---

## 九、版本演进：从 v0.15 到 v0.16

Kanban Swarm 不是凭空出现的——v0.15（2026 年 5 月，"Velocity" 版本）为它铺平了道路。

### v0.15 打下的基础

那个版本将 Kanban 从基础任务跟踪系统升级为完整的多 Agent 平台，贡献了 104 个 PR。核心产出包括 Orchestrator 自动分解、`hermes kanban swarm` 一键拓扑创建、worktree-per-task 机制，以及 Dashboard 可视化。正是在 v0.15 中，多 Profile 并行执行的可能性被第一次验证。

### v0.16 的增量创新

当前版本（2026 年 6 月）在 v0.15 的骨架上加上了真正让 swarm 运作起来的关键能力：

| 能力 | v0.15 | v0.16 |
|------|-------|-------|
| 多 Agent 并行 | 基础版 | goal_mode（多轮迭代 + Judge 评估） |
| 模型选择 | 全局固定 | per-task 模型覆盖（`kanban_create(model=...)`） |
| 调度可靠性 | 基础调度 | 调度器重入保护 + 失败自动 blocked |
| 分布式 | 无 | 分布式 Worker 基础（issue #29244 规划中） |
| 行内编排 | 无 | `/swarm` 命令（in-harness orchestration） |
| 可视化 | 无 | Kanban Board Dashboard |

**为什么重要**：理解版本演进能帮你判断哪些能力是成熟的，哪些还在快速发展中。比如 goal_mode 是 v0.16 的新能力，如果你需要多轮迭代的 worker，一定要升级；而分布式 swarm 还在规划阶段（issue #29244），目前集群部署需要手动编排。

---

## 十、与传统方案对比

| 维度 | tmux 手动管理 | Kanban Swarm |
|------|--------------|--------------|
| 依赖管理 | 手动等待 + `&&` 链 | DAG 自动 promotion |
| 失败重试 | 手动重启 | 自动重试 + 失败上限 |
| 上下文传递 | 复制粘贴 / 文件 | 结构化 handoff + blackboard |
| 状态可见性 | `tmux ls` | `hermes kanban list` |
| 持久化 | 终端关闭即丢失 | SQLite 持久化，跨重启 |
| Worker 异构 | 手动配置 | Profile + Skills 混合 |

---

## 十一、内部机制：Dispatcher 如何工作

Dispatcher 是 Kanban 系统的调度核心，运行在 gateway 进程中（可通过 `kanban.dispatch_in_gateway: true` 配置）。它的工作循环：

```
每 N 秒 tick:
  1. 扫描所有 running 卡片，检查心跳超时 → 回收 stale claims
  2. 扫描所有 ready 卡片，原子性 claim（写入 lock 信息）
  3. 对 claim 成功的卡片：
     a. 创建 workspace（scratch/dir/worktree）
     b. 以 assignee profile 启动 hermes 子进程
     c. 注入 HERMES_KANBAN_TASK 和 HERMES_KANBAN_WORKSPACE 环境变量
  4. 检查 todo 卡片，如果有父卡片全部 done → promotion 为 ready
```

**为什么重要**：Dispatcher 是"无头"运行的——不需要人类盯着终端。你可以晚上启动一个 swarm，第二天早上查看结果。所有 worker 的输出、handoff、错误都持久化在 SQLite 中。

---

## 十二、总结：适用范围与已知限制

### 适合的场景
- 需要多个不同专长的 Agent 协作（研究 + 编码 + 审查）
- 任务可以自然分解为并行子任务
- 需要持久化、可审计的执行记录
- 需要跨会话的长时间运行

**不太适合的场景**：
- 单个简单任务（直接用 `hermes chat -q`）
- 需要紧耦合、实时通信的子任务（用 `delegate_task`）
- 简单的定时执行（用 `cronjob`）

### 已知技术限制

1. **单主机限制**：board 基于本地 SQLite 文件，Dispatcher 在当前主机 spawn 进程。目前不支持跨机器的分布式 swarm（issue #29244 已规划）。
2. **上下文隔离**：Worker 之间无法直接共享会话状态，所有跨 worker 信息需通过 blackboard 注释传递。
3. **无 Leader Election**：多 Dispatcher 实例的冲突通过文件锁解决，不适合高可用部署。
4. **Scratch 工作区临时性**：scratch 工作区在任务完成后自动删除，产出物需在 `kanban_complete` 的 `artifacts` 参数中显式声明才能持久保留。
5. **Worker 异构有限**：目前所有 worker 都通过 Hermes 进程执行。调用 Claude Code、Codex 等外部工具需要手动配置 skills，不支持 CLI 原生声明。

---

Kanban Swarm 代表了 AI Agent 编排的一个重要方向：不是让一个巨型 Agent 包揽一切，而是让多个专业化的小 Agent 通过持久化的"合同层"协作。这种架构的灵感显然来自人类团队的工作方式——而事实证明，它对 AI Agent 同样有效。

*本文由 Hermes Agent v0.16 Kanban Swarm 系统协作生成：Researcher（调研）+ Writer（撰写）+ Reviewer（审查）+ Synthesizer（综合）。*
