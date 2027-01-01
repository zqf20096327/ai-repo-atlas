# phongptn93/vi-humanizer

⭐ 9 · JavaScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/phongptn93/vi-humanizer) · 个人维护

**给 AI agent 与写作者用的越南语文风检查与改写工具**

面向越南语文本的确定性 lint/修复工具：55 条规则分 10 组检测模板腔、翻译腔、拼写排版与称谓问题，按 7 种文体 preset 评分（0–100 模板度）。核心机制是与文本无关的事实核对——修复后比对数字、日期、人名、URL 等，若事实被改动则拒绝写入。以 Claude Code 插件、SKILL.md、CLI、GitHub Action、pre-commit 与 TypeScript API 多形态分发，Node ≥18、无外部依赖、可离线运行。明确声明不是 AI 检测工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 条规则、10 组别，7 种文体 preset（公文/邮件/报告等）
- fix 后做确定性事实核对（数字/百分比/日期/人名/URL），事实被改则拒绝写入
- 集成形态：Claude Code 插件、GitHub Action、SARIF、pre-commit、JS API
- 无外部包、不联网，可离线与内网运行

## 适用场景

- 审查 AI 生成或赶工写成的越南语公文的模板腔与格式错误
- 在 CI 中对 PR 内的越南语文档自动打注并按模板度阈值阻断
- 为组织强制执行禁用词与必用术语表

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Biên tập văn phong tiếng Việt cho AI agent và cho người viết.**
> L32: Lỗi đắt nhất khi "làm mượt" văn bản lại không nằm trong bảng trên: **đổi dữ kiện**. "Giảm 21.523 sản phẩm (−12,6%)"
> L45: |**Tích hợp**|Plugin Claude Code · GitHub Action một dòng · chú thích ngay trên PR · SARIF cho code scanning · pre-

## 星数曲线

```mermaid
xychart-beta
    title "phongptn93/vi-humanizer 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-20", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 10
    line [4, 5, 6, 8, 9, 9]
```

2026-12-03 4 → 2027-01-01 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `dd7a8720d002` · [字段定义](../../DATASET.md)*
