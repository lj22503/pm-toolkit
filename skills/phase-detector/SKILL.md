---
name: phase-detector
description: Use when you need to automatically detect which product development phase the user is currently in — based on conversation context, keywords, and recent activities
---

# Phase Detector

## Overview

自动推断用户当前所处产品阶段（Discover / Plan / Design / Develop / Code Review / QA / Ship / Retro），用于触发对应技能推荐和阶段门禁校验。

## When to Use

- 对话开始时（自动触发）
- 用户切换话题时
- 执行技能前需要确认阶段时

## Phase Definitions

| Phase | Description | Key Indicators |
|-------|-------------|-----------------|
| Discover | 发现机会、验证问题 | 新想法、用户是谁、市场多大、值不值得做 |
| Plan | 需求分析、PRD、优先级 | PRD、backlog、用户故事、优先级、RICE |
| Design | 交互/视觉设计、spec | 设计稿、UI、UX、design system、mermaid |
| Develop | 代码实现 | 写代码、TDD、bug fix、subagent |
| Code Review | 审查、验证 | code review、diff、PR review |
| QA | 测试、验收 | QA、测试、找bug、ship-check |
| Ship | 发版、GTM | 发版、deploy、GTM、battlecard |
| Retro | 复盘、学习 | retro、回顾、学到了、sprint |

## Detection Method

**Primary: Keyword Matching**

```
DISCOVER: 发现、新机会、产品发现、头脑风暴、OST、机会树、用户画像、TAM、市场规模、值得做吗、discover
PLAN: PRD、写PRD、需求文档、用户故事、backlog、优先级、RICE、triage、spec this out
DESIGN: 设计、UI、UX、设计稿、design system、mermaid、画图
DEVELOP: 开发、写代码、TDD、bug fix、subagent、investigate、根因
CODE_REVIEW: 代码审查、review this、diff、verify、PR review
QA: QA、测试、找bug、test scenarios、ship-check、性能
SHIP: 发版、ship it、deploy、GTM、plan-launch、battlecard
RETRO: retro、回顾、复盘、sprint、学到了、learnings
```

**Secondary: Semantic Inference**

当关键词不明确时，使用 LLM 推断：

```
User: "帮我看看这个PRD有没有问题"
→ Phase: Plan (PRD 相关)
→ Confidence: High

User: "这段代码报错了"
→ Phase: Develop (代码 + bug)
→ Confidence: High

User: "看看有没有安全问题"
→ Phase: QA (安全审计)
→ Confidence: High
```

## Detection Prompt

```
You are a PM Phase Detector. Given the user's current input, detect the product development phase.

Current Input: {user_input}

Phases: Discover | Plan | Design | Develop | Code Review | QA | Ship | Retro

Detect:
1. Which phase is the user most likely in?
2. What is your confidence (high/medium/low)?
3. What keywords or signals support this detection?

Output format:
- Phase: [detected phase]
- Confidence: [high/medium/low]
- Signals: [list of detected signals]
```

## Phase Transition Detection

如果检测到阶段跨越（用户从 Develop 跳到 Discover），给出提示：

```
⚠️ 检测到阶段切换：Develop → Discover
当前行为与阶段目标可能不匹配，需要确认。
```

## Hard Gate

**GATE: Phase Must Be Detected**
- 如果无法检测到明确阶段 → 询问用户"你现在在做哪个阶段？"
- 避免默认到 discover，尊重用户实际所处阶段
