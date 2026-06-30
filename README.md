# PM Toolkit

产品经理的 AI 助手工具箱，覆盖从"发现问题"到"发版复盘"的完整周期。

## 核心功能

- **自动推断阶段** — 不用手动选择，AI 自动判断你现在在做哪个阶段
- **主动提示** — 进入关键阶段时提示你可能需要的工具
- **阶段门禁** — 帮助你在正确的时间做正确的事

## 8 个产品阶段

| 阶段 | 做什么 | 关键产出 | Iron Law |
|------|--------|---------|---------|
| Discover | 发现机会、验证问题 | 用户问题、市场规模 | brainstorming gate |
| Plan | 需求结构化、PRD | PRD、Backlog、优先级 | brainstorming gate |
| Design | 交互/视觉设计 | 设计稿、Spec | writing-plans gate |
| Develop | 代码实现 | 代码、测试 | tdd + investigate iron law |
| Code Review | 审查验证 | 审查意见 | verification gate |
| QA | 测试验收 | 测试结果、Bug列表 | - |
| Ship | 发版GTM | PR、Changelog | - |
| Retro | 复盘学习 | 学习点、改进行动 | - |

## 纪律层（Superpowers Iron Laws）

每个阶段强制执行的铁律：

- **Discover → Plan**: `brainstorming` — 设计文档未批准前禁止写代码
- **Plan → Design**: `brainstorming` — 口头批准不算，必须书面
- **Design → Develop**: `writing-plans` — spec 未完成前禁止实现
- **Develop**: `tdd` — 无测试不写代码
- **Develop**: `investigate` — 无根因不修复
- **Review → Ship**: `verification` — 声称完成前必须验证

## 快速开始

每次对话开始时，AI 自动检测你的阶段并推荐工具。

如果检测不对，说"我是 [阶段名]" 手动纠正。

## 触发词示例

- "帮我写个PRD" → Plan 阶段
- "头脑风暴" → Discover 阶段
- "找找这个页面的bug" → Develop 阶段（investigate）
- "发版" → Ship 阶段
