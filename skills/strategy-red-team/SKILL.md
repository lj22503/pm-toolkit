---
name: strategy-red-team
description: "Red-team a PRD, roadmap, or strategy by attacking its load-bearing assumptions before reality does. Steelmans then attacks each claim, ranks failure modes by impact × likelihood × cheapness-to-test."
---

# Strategy Red-Team

## Purpose

攻击 PRD/路标/策略的承重假设，在现实之前找到弱点。

**Goal:** 更锐利的决策，不是更长的风险列表。
5个真实的 kill-assumptions 比20个泛泛风险更有价值。

## When to Use

- 压力测试计划
- 挑战假设
- 准备高管评审

## Instructions

1. **Extract every claim.** 从计划中列出所有断言。
   分离 **承重** claims（如果 false，计划就死了）从装饰性 ones。

2. **Steelman, then attack.** 对每个承重 claim：
   - 先说最强版本为什么它可能是对的
   - 然后攻击它 — 不是攻击稻草人

3. **Write each failure mode as "Fails if ___."**
   要具体可证伪。

4. **Rank by (impact if wrong) × (likelihood wrong) × (cheapness to test).**
   列表顶部 = 这周要测试的。

5. **For each surviving kill-assumption:**
   - **Fails if:** 打破计划的具体条件
   - **Evidence to get this week:** 这周要拿到的具体数据/对话
   - **Kill criterion:** 会停止或改变路线的阈值
   - **Cheapest test:** 最小的实验

## Output Format

```
## Red-Team: [plan in one line]

### Top Kill-Assumptions (ranked)
For each (3–5 max):
- **Claim:** [the load-bearing assertion]
- **Fails if:** [concrete, falsifiable condition]
- **Evidence to get this week:** [specific]
- **Kill criterion:** [threshold]
- **Cheapest test:** [smallest experiment]

### What's Well-Reasoned
[State explicitly what holds up — don't manufacture doubt]

### What I Couldn't Assess
[Gaps where the plan didn't give enough to judge]
```
