# Helix — 状态机驱动的工作流编排器

一个 Claude Code skill，用于生成自包含的项目级迭代开发工作流。用户定义自己的 phase 和转移规则，Helix 将其组装成状态机，输出一个独立运行的 workflow skill。

## 核心思想

**Agent 驱动的迭代需要结构。** 没有结构，长时间的开发循环会失控——agent 忘记自己试过什么，重复犯错，没有清晰的进度感知。

Helix 用**状态机**解决这个问题：

- 每个 phase（coding、review、build、test、analysis 等）是一个状态
- outcome（success、failure 等）驱动状态之间的转移
- 状态持久化到磁盘，session 中断后可恢复
- 经验记忆让 agent 跨迭代学习

**核心原则：Helix 只负责构建工作流，构建完即退出。** 生成的 workflow skill 是项目级的、完全自包含的。运行时只加载生成的 skill，不再需要 Helix。

## 架构

```
Helix（构建器，用户级 skill）
  │
  │  访谈 → 定义 phase → 配置转移规则 → 生成
  │
  ▼
生成的 Workflow Skill（项目级，独立运行）
  ├── SKILL.md              ← 轻量分发器（~114 行）
  ├── references/
  │   ├── state-machine.json       ← phase 定义 + 转移规则
  │   ├── runtime-protocol.md      ← 完整协议（仅在错误/恢复时加载）
  │   ├── distillation-protocol.md ← 仅在 distill:true 的 phase 完成时加载
  │   ├── runtime-guide.md         ← 经验记忆文档 + 常见错误
  │   ├── feedback-mechanisms.md   ← 反馈模式文档
  │   ├── phases/                  ← 每个 phase 的具体指令
  │   └── experience/              ← 每个 phase 的精炼经验
  ├── .workflow-state.json          ← 运行时状态（项目目录下）
  └── .workflow-experience.jsonl    ← 原始经验审计日志（项目目录下）
```

## 用法

### 安装

将 `helix/` 目录复制到 `~/.claude/skills/helix/`。

### 构建工作流

在 Claude Code 中，进入你的项目目录：

> "我想构建一个迭代工作流：编码 → 审查 → 编译 → 测试 → 分析"

Helix 引导你完成：
1. 定义 phase（名称、描述、内容来源）
2. 定义转移规则（成功/失败后去哪里）
3. 配置蒸馏（哪些 phase 触发经验精炼）
4. 选择反馈模式（auto/confirm/delta）
5. 设置终止条件和迭代上限

产物：项目级 workflow skill，位于 `<project>/.claude/skills/<name>/`。

### 运行迭代

加载生成的 workflow skill，说：

> "start iteration"

Agent 自主跟随状态机执行。session 中断后恢复：

> "resume iteration"

### 修改工作流

> "我想在测试前加一个 review phase"

Helix 重新加载并修改已有的工作流。

## 用法案例

### 内核驱动开发

```json
{
  "name": "kernel-driver-iteration",
  "phases": {
    "coding": {
      "description": "实现代码修改",
      "skill_ref": "references/phases/coding.md",
      "transitions": { "done": "review" }
    },
    "review": {
      "description": "代码审查",
      "skill_ref": "references/phases/review.md",
      "distill": true,
      "transitions": {
        "approved": "build",
        "issues_found": "coding"
      }
    },
    "build": {
      "description": "编译构建",
      "skill_ref": "references/phases/build.md",
      "transitions": {
        "success": "test",
        "failure": "coding"
      }
    },
    "test": {
      "description": "运行测试",
      "skill_ref": "references/phases/test.md",
      "distill": true,
      "transitions": {
        "all_pass": "analysis",
        "shallow_fail": "coding",
        "deep_fail": "analysis"
      }
    },
    "analysis": {
      "description": "分析结果",
      "skill_ref": "references/phases/analysis.md",
      "distill": true,
      "transitions": {
        "target_met": "complete",
        "target_not_met": "coding"
      }
    },
    "complete": {
      "description": "迭代完成",
      "type": "terminal"
    }
  },
  "entry": "coding"
}
```

```
coding ──(done)──→ review ──(approved)──→ build ──(success)──→ test ──(all_pass)──→ analysis ──(target_met)──→ complete
  ↑                  │                       │                     │                       │
  │            (issues_found)           (failure)          (shallow_fail)          (target_not_met)
  └──────────────────┴───────────────────────┴─────────────────────┘                       │
  ↑                                                                                       │
  └─────────────────────────────────────────────────────────────────────────────────────────┘
                                     test ──(deep_fail)──→ analysis
```

## 关键概念

### 状态机

Phase 是状态，outcome 是转移。Agent 确定性地跟随状态图——不能跳过 phase，不能编造 outcome。

### 蒸馏

可配置的 per-phase 经验精炼。当 `distill: true` 时：
1. **经验蒸馏** — 原始日志 → 分类精炼文件
2. **工作流自改进** — 检测 phase 指令中的缺陷并提出改进建议（由 feedback_mode 控制）

### 经验记忆

双层系统：
- `.workflow-experience.jsonl` — write-only 审计日志（运行时不加载）
- `references/experience/{phase}.md` — 每个 phase 的精炼经验（按需加载）

### 与 Superpowers 的分工

Helix 和生成的 workflow 是**调度层**（我在哪个 phase，下一步去哪）。Superpowers skills（TDD、debugging、verification）是**执行层**（如何把工作做好）。两者互补而非冲突。

### 延迟加载设计

生成的 SKILL.md（~114 行）内嵌完整的 10 步运行时循环。参考文件（runtime-protocol.md、distillation-protocol.md）仅在需要时加载——错误处理、session 恢复或蒸馏。正常迭代只消耗 SKILL.md 的上下文。

---

## 版本历史

### V1 — 初始设计

**设计思路**：状态机编排器 + 三个子元 skill（dev/eva/analysis）+ skill 工厂模式。

- 编排器访谈用户，然后委派子元 skill 生成各 phase 的 skill
- 每个子元 skill（dev、eva、analysis）负责生成一种类型的 phase skill
- 产物是每个项目多个 skill

**问题**：
- 活动部件太多——三个子元 skill 增加了复杂度但价值不成比例
- "skill 工厂"模式对用户实际需求来说过度工程化
- 用户的思维模式是"把这些阶段串起来"，而不是"给每个阶段生成一个 skill"

### V2 — 状态机 + 迭代记忆

**变更**：消除子元 skill，Helix 变成纯状态机构建器，内置迭代记忆。

主要变更：
- **消除子元 skill** — Helix 直接生成每个项目一个 workflow skill，而非多个 phase skill
- **添加迭代记忆** — `experience.jsonl`（原始日志）+ `lessons-learned.md`（精炼总结），防止 50+ 轮迭代中重复犯错
- **添加 context_carry** — 结构化的跨 phase 数据传递
- **添加 history 裁剪** — 归档旧记录防止状态文件膨胀

**为什么改**：用户需要长时间迭代（50+ 轮），agent 需要记住自己试过什么。子元 skill 架构无法支持这种需求。

### V2.1 — 蒸馏 + 上下文优化

**变更**：经验可配置、减少上下文占用、构建与运行分离。

主要变更：
- **分类经验文件** — 用 `experience/{phase}.md` 替代单一 `lessons-learned.md`。每个 phase 只加载自己的经验，而非全部类别。
- **write-only 审计日志** — `experience.jsonl` 运行时不再加载进上下文，仅供蒸馏环节读取。
- **可配置蒸馏** — 每个 phase 的 `distill: true` 标志，替代硬编码的"迭代末更新经验"。蒸馏现在包含工作流自改进（根据执行中的缺陷更新 phase 指令）。
- **构建/运行分离** — Helix 仅用于构建。生成的 workflow skill 是完全自包含的项目级 skill，运行时不依赖 Helix。
- **延迟加载引用** — 生成的 SKILL.md 内嵌 10 步运行时循环。参考文件（309 行 runtime-protocol、113 行 distillation-protocol）仅在需要时加载（错误、蒸馏、session 恢复）。
- **outcome 判定提示** — 构建协议现在会要求用户定义非平凡 outcome（如 `shallow_fail` vs `deep_fail`）的区分标准。
- **max_iterations 安全网** — 构建协议建议初始运行设置默认上限。

**为什么改**：V2 的单一 `lessons-learned.md` 浪费上下文（加载所有类别但只需一个）。蒸馏硬编码在迭代末尾而非 per-phase。生成的 skill 运行时依赖 Helix。136 行 SKILL.md + 309 行 runtime-protocol 每次迭代都加载，但大部分内容与正常迭代无关。
