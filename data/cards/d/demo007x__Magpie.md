# demo007x/Magpie

⭐ 46 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/demo007x/Magpie) · [官网](https://demo007x.github.io/Magpie/) · 个人维护 · 中文 README

**面向 macOS/Windows 用户的划词 AI 翻译/解释/摘要悬浮工具**

Tauri 2 + Rust + React 构建的划词工具：在任意应用中选中文本或截取屏幕区域，弹出悬浮条流式返回 AI 翻译、解释与摘要，并提供复制、搜索、朗读、词典、日历、存入 Obsidian/Anki 等共 16 个动作；图片、视频与扫描件内容经设备端 OCR 走同样流程。模型服务采用 BYOK，预置多家服务商并支持任意 OpenAI 兼容端点；另含 10 条机器翻译通道与离线词典。macOS 需辅助功能等权限，Windows 无需授权；密钥明文存本地 JSON，无遥测与账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意应用划词触发悬浮条，AI 动作流式输出且可自定义（名称+提示词+图标）
- 屏幕区域 OCR：设备端识别，可一键接翻译/解释/摘要
- BYOK 模型服务：预置多家服务商及任意 OpenAI 兼容端点（Chat Completions / Responses）
- 实体感知动作：链接、电话、日期等自动识别并可批量操作；结果直写 Obsidian 与本地 Anki

## 适用场景

- 阅读外文资料时划词即时翻译或解释生词
- 把网页选段一键存进 Obsidian 日记或做成 Anki 卡片
- 截图识别图片/视频里的不可选文本并继续处理
- 从文本中提取链接、电话、日期并批量加入日历

## 场景标签

`AI 助手` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L23: **Magpie (拾趣)** is a text-selection AI tool: select text in *any* app on macOS or Windows, or capture a region of t
> L72: - **BYOK model services** — bring your own API key; one-click presets for DeepSeek, Volcengine (Doubao), Zhipu, Kim

## 星数曲线

```mermaid
xychart-beta
    title "demo007x/Magpie 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-30", "2027-01-01"]
    y-axis "stars" 38 --> 47
    line [39, 40, 41, 42, 43, 44, 45, 46, 46]
```

2026-12-03 39 → 2027-01-01 46（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d52ee3b67c1b` · [字段定义](../../DATASET.md)*
