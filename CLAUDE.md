# PM Toolkit

## 项目定位

产品经理的 AI 工具箱，基于三框架工作流（Discover → Define → Design → Develop → Review → QA → Ship → Retro），把 pm-skills / gstack / superpowers 的技能按阶段组织，实现**自动推断阶段 + 主动提示**。

## 8 个产品阶段

| 阶段 | 核心任务 | 关键产出 |
|------|---------|---------|
| Discover | 发现机会、验证问题 | 用户问题、市场规模、机会定义 |
| Plan | 需求结构化、PRD、优先级 | PRD、Backlog、优先级排序 |
| Design | 交互/视觉设计、Spec | 设计稿、Mermaid图、Spec文档 |
| Develop | 代码实现、TDD | 代码、测试 |
| Code Review | 审查、验证 | 审查意见、Approved |
| QA | 测试、验收 | 测试结果、Bug列表 |
| Ship | 发版、GTM | PR、Changelog、版本号 |
| Retro | 复盘、学习 | 学习点、改进行动 |

## 纪律层（Superpowers Iron Laws）

每个阶段的 gate 强制执行：

- **Discover → Plan**: `brainstorming` gate — 设计文档未批准前禁止写代码
- **Plan → Design**: `writing-plans` gate — spec 未完成前禁止实现
- **Design → Develop**: `brainstorming` 第7步 — 用户书面批准 spec 后才能进开发
- **Develop**: `test-driven-development` iron law — 无测试不写代码
- **Develop → Review**: `investigate` iron law — 无根因不修复
- **Review → Ship**: `verification-before-completion` — 声称完成前必须验证

## 使用方式

每次对话开始时：
1. phase-detector 自动检测当前阶段
2. phase-gate 校验是否符合阶段目标
3. router 推荐最小工具集（2-3个）
4. 用户确认后执行
