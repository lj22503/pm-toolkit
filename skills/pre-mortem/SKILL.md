---
name: pre-mortem
description: "Run a pre-mortem risk analysis on a PRD or launch plan. Categorizes risks as Tigers (real problems), Paper Tigers (overblown concerns), and Elephants (unspoken worries), then classifies as launch-blocking, fast-follow, or track."
---

# Pre-Mortem: Risk Analysis for Product Launch

## Purpose

对 PRD 或发版计划做预验尸分析，想象失败然后倒推识别真实风险。

## When to Use

- 准备发版
- 压力测试产品计划
- 识别可能出错的地方

## Instructions

1. **Gather the PRD**: 读取产品计划，了解目标市场、关键假设、时间线

2. **Think Step by Step**:
   - 想象产品 14 天后上线
   - 想象它失败了 — 客户不采用，收入目标未达，声誉受损
   - 哪里出了问题？

3. **Categorize Risks**:

   **Tigers**: 真实问题，可能导致项目失败
   - 基于证据、过往经验、清晰逻辑
   - 需要行动

   **Paper Tigers**: 表面valid，但不太可能或夸大
   - 不值得重要资源投入
   - 记录以对齐干系人

   **Elephants**: 团队没有充分讨论的问题
   - 可能是真的，不确定
   - 发版前需要调查

4. **Classify Tigers by Urgency**:

   **Launch-Blocking**: 发版前必须解决
   - 核心功能坏掉、法规障碍、关键客户依赖未满足

   **Fast-Follow**: 上线后 30 天内解决
   - 性能问题、次要功能未完成

   **Track**: 上线后监控；有情况再解决
   - 好有功能、边缘情况

5. **Create Action Plans**: 每个 Launch-Blocking Tiger:
   - 清晰描述风险
   - 具体缓解行动
   - 最佳 owner
   - 决策/完成日期

## Output Format

```
## Pre-Mortem Analysis: [Product Name]

### Tigers (Real Risks)
[List each real risk with category and mitigation plan]

### Paper Tigers (Overblown Concerns)
[List each, explain why it's not a true risk]

### Elephants (Unspoken Worries)
[List each, recommend investigation approach]

### Action Plans for Launch-Blocking Tigers
For each: Risk, Mitigation, Owner, Due Date
```

Save as `PreMortem-[product-name]-[date].md`
