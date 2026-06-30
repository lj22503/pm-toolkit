---
name: orchestrator
description: Use when executing the PM Toolkit pipeline — coordinates phase detection, gate validation, skill routing, and feedback logging
---

# Pipeline Orchestrator

## Overview

执行 PM Toolkit 的完整流水线：
`Phase Detection → Gate Validation → Skill Routing → Execution → Feedback Logging`

## When to Use

- 每次 PM Toolkit 对话开始时
- 需要完整流水线执行时

## Pipeline Flow

```
User Input
    │
    ▼
[Stage 1: Phase Detection]
    │ phase-detector 自动推断阶段
    ▼
[Stage 2: Gate Validation]
    │ phase-gate 校验是否符合阶段目标
    ├─ Pass → 获得 approved-phase
    └─ Fail → 提示阶段不匹配，询问确认
    ▼
[Stage 3: Skill Routing]
    │ router 基于 approved-phase 推荐技能
    ▼
[Stage 4: Skill Execution]
    │ 执行用户选择的技能
    ▼
[Stage 5: Feedback Logging]
    │ feedback-learner 静默记录
    ▼
Pipeline Complete
```

## Context Passing

所有 stage 之间通过 pipeline context 传递数据：

```
context = {
  "phase": "discover",
  "confidence": "high",
  "signals": ["新想法", "值不值得做"],
  "approved_phase": "discover",
  "selected_skill": "discover-brainstorm",
  "skill_result": {...}
}
```

## Hard Gates

1. **Pre-Stage Gate**: 必须 phase detection 完成才能进 routing
2. **Phase Gate**: 必须 phase validation 通过才能进 skill execution
3. **Post-Stage Gate**: 必须 skill execution 完成才能 log feedback

## Anti-Patterns

- 跳过 phase detection 直接推荐技能
- 绕过 gate validation 执行技能
- 在 feedback 未记录前结束 pipeline
