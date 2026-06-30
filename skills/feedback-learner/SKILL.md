---
name: feedback-learner
description: Use when you need to silently capture user corrections and maintain a feedback log for the PM Toolkit — detects negation signals and queues manifest updates
---

# Feedback Learner

## Overview

后台静默捕获用户否定信号，记录路由错误，生成待确认的 trigger 映射更新队列。

**用户无感知**，完全后台运行。

## When to Use

- 任何 PM Toolkit 交互后
- Pipeline 结束时自动触发

## Feedback Data Format

**data/feedback-log.jsonl**

```jsonl
{"ts": "2026-06-26T10:00:00Z", "phase": "discover", "user_expr": "写PRD", "routed_skill": "create-prd", "negation": false}
{"ts": "2026-06-26T10:01:00Z", "phase": "discover", "user_expr": "不对，我是想发现", "routed_skill": "create-prd", "negation": true, "correct_skill": "discover-brainstorm"}
```

## Negation Signal Detection

Monitor user input for:
- 不对、不是、换个、重来
- no、not that、wrong、different

## Hard Gate

- 反馈记录必须写入 data/feedback-log.jsonl
- manifest 更新需人工确认后才能执行
