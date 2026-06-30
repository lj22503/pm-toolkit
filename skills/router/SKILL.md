---
name: router
description: Use when you need to route a PM task to the correct skill based on the detected phase — reads manifest.yaml to get available skills and their phase associations
---

# Router Skill

## Overview

根据当前阶段（phase）从 manifest.yaml 筛选推荐技能，输出**最小工具集**（而非全量），降低选择成本。

## When to Use

- Phase Gate 通过后
- 用户询问"我该用什么工具"
- 需要推荐技能时

## Routing Flow

```
Current Phase
    │
    ▼
Load manifest.yaml
    │
    ▼
Filter skills by phase
    │
    ▼
Sort by:
  1. gate_required = true (优先推荐有门禁的技能)
  2. relevance score (关键词匹配度)
    │
    ▼
Recommend top 2-3 skills
    │
    ▼
Present to user with brief description
```

## Phase-Specific Recommendations

### Discover
推荐 top 3：
1. `discover-brainstorm` — 完整发现周期（gate: brainstorming）
2. `opportunity-solution-tree` — 机会树结构化分析
3. `office-hours` — 方向不清时问 PM 专家

### Plan
推荐 top 3：
1. `create-prd` — 写 PRD（有 brainstorming gate）
2. `user-stories` — 分解用户故事
3. `prioritization-frameworks` — 优先级排序

### Design
推荐 top 3：
1. `brainstorming` — 设计前奏（gate: 书面批准）
2. `spec` — 生成规格文档
3. `plan-eng-review` — 技术评审

### Develop
推荐 top 3：
1. `tdd` — TDD 驱动开发（iron law: 无测试不写代码）
2. `investigate` — 根因调试（iron law: 无根因不修复）
3. `subagent-driven-development` — 并行任务执行

### Code Review
推荐 top 3：
1. `verification-before-completion` — Evidence before claims（iron law）
2. `review` — 代码审查
3. `codex` — AI 独立审查

### QA
推荐 top 2：
1. `qa` — 测试验证
2. `metrics-dashboard` — 指标验证

### Ship
推荐 top 2：
1. `ship` — 完整发版流程
2. `gtm-strategy` — GTM 策略

### Retro
推荐 top 2：
1. `retro` — Sprint 回顾
2. `learn` — 记录学习点

## Output Format

```
📦 当前阶段：Plan

推荐技能：
1. create-prd ⚡ — 创建完整产品需求文档
   触发词：PRD，写PRD、需求文档
   ⚡ 有 brainstorming gate

2. user-stories — 分解为 backlog
   触发词：用户故事、backlog

3. prioritization-frameworks — 优先级框架
   触发词：优先级、RICE、MoSCoW

你想用哪个？
```

## Hard Gate

**GATE: Manifest Required**
- manifest.yaml 缺失 → BLOCK
- 无匹配技能 → 路由到 default_skill

## Anti-Patterns

- 推荐全量技能而非最小集
- 不展示 gate_required 标记
- 忽略 feedback 修正路由