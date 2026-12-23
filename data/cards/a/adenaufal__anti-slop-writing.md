# adenaufal/anti-slop-writing

⭐ 156 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/adenaufal/anti-slop-writing) · 个人维护

**消除 AI 写作风格痕迹的可复用提示词指南**

提供一套用于写作与编辑场景的可复用提示词（Full/Lite 两版，印尼语与英语），用于让 AI 写作更贴近作者本人的声音；支持以 .skill 包形式导入支持 skill 的平台（Claude.ai、Gemini、ChatGPT 等），或直接将 Lite 文本粘贴到对话与指令栏。提供 AGENTS.md/GEMINI.md/system-prompt.md 适配器、模型风格模式参考与构建/校验脚本。README 明确说明 v4.2 无新模型生成测试，且不保证通过 AI 检测器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Full 与 Lite 双版本，覆盖印尼语与英语
- .skill 包可导入 Claude.ai/Gemini/ChatGPT，Lite 文本可粘贴到任意对话
- 提供 SKILL.md 安装路径与 AGENTS.md/GEMINI.md/system-prompt.md 适配器
- 附带 build_skills.py 构建与校验脚本及 evaluations 目录

## 适用场景

- 写作时让 AI 编辑我的草稿而不破坏事实与语气
- 在 Claude Code 或 Cursor 项目中作为 skill/规则文件使用
- 按模型风格模式参考核对文本中的 AI 写作痕迹

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L7: anti-slop-writing adalah panduan yang bisa dipakai ulang untuk membantu AI menulis dan menyunting dengan lebih jelas
> L9: Anda bisa memakai teksnya langsung di percakapan menulis, atau mengimpor paket `.skill` jika platform Anda mendukung
> L66: ### Pasang sebagai skill

## 星数曲线

```mermaid
xychart-beta
    title "adenaufal/anti-slop-writing 星数(近 6 点)"
    x-axis ["2026-10-18", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 150 --> 157
    line [151, 153, 154, 155, 156, 156]
```

2026-10-18 151 → 2026-12-23 156（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `aaccf18169c2` · [字段定义](../../DATASET.md)*
