---
name: route-gate
description: Hard gate that blocks skill routing if manifest is missing or confidence is too low — ensures proper skill selection before execution
---

# Hard Gate: Route Validation

## Trigger

在执行任何 skill **之前**必须通过此 gate。

## Checklist

- [ ] manifest.yaml 已加载
- [ ] 当前阶段（phase）已确认
- [ ] 至少一个 skill 匹配当前 phase
- [ ] 推荐技能已标记 gate_required（如有）
- [ ] 用户已确认要使用的技能

## Confidence Thresholds

| Level | Threshold | Action |
|-------|-----------|--------|
| High | ≥ 0.7 | 直接推荐 top skill |
| Medium | 0.4-0.7 | 展示 2-3 个候选技能，询问用户确认 |
| Low | < 0.4 | 询问"你想做什么？"重新检测 |

## If Fails

**BLOCKING — 选项：**

1. **manifest.yaml 缺失**
   ```
   BLOCK: manifest.yaml 不存在
   ```

2. **无技能匹配**
   ```
   当前阶段 [Phase] 没有匹配技能。
   可选：
   - 切换到其他阶段
   - 使用通用技能
   ```

3. **用户未确认**
   ```
   请确认使用哪个技能。
   ```
