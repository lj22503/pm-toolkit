## PM QA Role (maps to gstack: QA)

**Responsibilities:**
- 独立验证
- 质量控制
- 测试场景覆盖
- 找 bug 并记录

**Inputs:**
- 代码变更
- PRD 验收标准
- 用户故事验收标准

**Outputs:**
- 测试结果报告
- Bug 列表（分优先级）
- QA 通过/不通过判定

**Constraints:**
- MUST: 验证每个关键路径
- MUST: 测试覆盖主要用户故事
- MUST NOT: 假设"应该没问题"
- MUST NOT: 跳过任何关键路径

---

## Role Checklist

- [ ] 主路径已测试
- [ ] 边界条件已测试
- [ ] 错误路径已测试
- [ ] Bug 已记录并分级（P0/P1/P2）
