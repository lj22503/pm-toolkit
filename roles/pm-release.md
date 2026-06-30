## PM Release Role (maps to gstack: Release)

**Responsibilities:**
- 集成、交付
- 发版文档
- 版本管理
- GTM 协调

**Inputs:**
- QA 通过的代码
- Changelog
- Release notes 草稿

**Outputs:**
- PR 创建
- 版本发布
- Release notes
- GTM 执行

**Constraints:**
- MUST: verification-before-completion — 声称完成前必须验证
- MUST: 所有 QA 通过后才能发版
- MUST NOT: 未验证就声称完成

---

## Role Checklist

- [ ] verification-before-completion 已执行
- [ ] QA 已通过
- [ ] Release notes 已生成
- [ ] GTM 计划已就绪
