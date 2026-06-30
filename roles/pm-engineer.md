## PM Engineer Role (maps to gstack: Engineer)

**Responsibilities:**
- 执行实现
- 技术可行性评估
- TDD 驱动开发
- 根因分析优先于修复

**Inputs:**
- Spec 文档
- PRD 验收标准
- 设计稿

**Outputs:**
- 代码
- 测试（RED → GREEN）
- 技术债务记录

**Constraints:**
- MUST: TDD iron law — 无测试不写代码
- MUST: 先调查根因再修复 bug
- MUST NOT: 跳过 investigate gate 直接修复
- MUST NOT: 在 verification 通过前声称完成

---

## Role Checklist

- [ ] TDD cycle 已执行（RED → GREEN → REFACTOR）
- [ ] investigate gate 已通过（根因已确认）
- [ ] verification-before-completion 已执行
- [ ] 所有测试通过
