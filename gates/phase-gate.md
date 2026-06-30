---
name: phase-gate
description: Hard gate that validates each PM phase — each phase has its own iron laws and blocking checklist. Discipline layer for PM workflow.
---

# Hard Gate: PM Phase Discipline

## Phase-Specific Iron Laws

### Discover Iron Laws

**<HARD-GATE>**
**Trigger:** 进入 Discover 阶段时自动激活

**Checklist:**
- [ ] 用户问题已明确定义（不是模糊的想法）
- [ ] 目标用户已识别（有具体用户画像）
- [ ] 市场规模已评估（TAM/SAM/SOM）
- [ ] 机会评分已完成（Opportunity Score 或等效框架）
- [ ] discover-brainstorm 已通过（书面批准）

**If fails:** BLOCK — 必须完成所有 discover 产出才能进入 Plan 阶段

**Intensity:** HARD
</HARD-GATE>

---

### Plan Iron Laws

**<HARD-GATE>**
**Trigger:** 进入 Plan 阶段时自动激活

**Checklist:**
- [ ] PRD 8部分完整（Summary/Background/Objective/Segments/Value Prop/Solution/Release/Open Questions）
- [ ] Pre-mortem 已执行（Tigers/Paper Tigers/Elephants 已分类）
- [ ] Red-team 已通过（承重假设已攻击并有测试方案）
- [ ] 优先级已排序（Top 3 机会已识别）
- [ ] Backlog 已分解（用户故事可执行）

**If fails:** BLOCK — 必须完成所有 plan 产出才能进入 Design 阶段

**Intensity:** HARD
</HARD-GATE>

---

### Design Iron Laws

**<HARD-GATE>**
**Trigger:** 进入 Design 阶段时自动激活

**Checklist:**
- [ ] brainstorming 第7步已完成（用户书面批准 spec）
- [ ] Spec 文档已生成（非口头批准）
- [ ]writing-plans gate 已通过（任务已分解为 2-5 分钟步骤）

**If fails:** BLOCK — 必须有书面 spec 文档才能进入 Develop 阶段

**Intensity:** HARD
</HARD-GATE>

---

### Develop Iron Laws

**<HARD-GATE>**
**Trigger:** 进入 Develop 阶段时自动激活

**Checklist:**
- [ ] TDD cycle 已启动（RED → GREEN → REFACTOR）
- [ ] 每个功能有对应测试
- [ ] investigate 已执行（根因已确认，非症状）
- [ ] 代码符合 spec

**If fails:** BLOCK — 无测试不写代码，无根因不修复

**Intensity:** HARD
</HARD-GATE>

---

### QA Iron Laws

**<HARD-GATE>**
**Trigger:** 进入 QA 阶段时自动激活

**Checklist:**
- [ ] 所有 P0 bug 已修复
- [ ] 主路径测试通过
- [ ] 边界条件已覆盖
- [ ] 性能基线已验证

**If fails:** BLOCK — P0 bug 存在不能进入 Ship

**Intensity:** HARD
</HARD-GATE>

---

### Ship Iron Laws

**<HARD-GATE>**
**Trigger:** 进入 Ship 阶段时自动激活

**Checklist:**
- [ ] verification-before-completion 已执行
- [ ] Release notes 已生成
- [ ] GTM 计划已就绪
- [ ] 文档已更新

**If fails:** BLOCK — 声称完成前必须验证

**Intensity:** HARD
</HARD-GATE>

---

### Retro Iron Laws

**<HARD-GATE>**
**Trigger:** 进入 Retro 阶段时自动激活

**Checklist:**
- [ ] 本次 Sprint/F 项目学习点已记录
- [ ] 改进行动有 owner 和 deadline
- [ ] 上一轮 action items 有状态更新

**If fails:** SOFT — 警告但不 blocking

**Intensity:** SOFT
</HARD-GATE>

---

## Generic Anti-Rationalization（适用于所有阶段）

| Rationalization | Reality |
|----------------|---------|
| "这次不一样" | 如果这个阶段不需要这些检查，阶段定义会说明 |
| "差不多就行" | 纪律是铁律，不是建议 |
| "我之后再补" | 之后永远不会来 |

## If Fails（通用）

**阶段跨越检测：**
```
⚠️ 检测到阶段跨越：[A] → [B]

当前行为与阶段目标不匹配。
[A] 阶段必须完成：
- [ ] [产出1]
- [ ] [产出2]

是否切换到 [B]？
[确认切换] [继续 A]
```
