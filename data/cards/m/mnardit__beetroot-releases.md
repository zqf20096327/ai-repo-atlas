# mnardit/beetroot-releases

⭐ 356 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/mnardit/beetroot-releases) · [官网](https://max.nardit.com/beetroot) · 个人维护

**给 Windows 用户的开源剪贴板管理器：可搜索历史、标签、OCR 与可选 AI**

基于 Tauri/Rust 的 Windows 10/11 剪贴板管理器：保存可搜索的剪贴历史（重启后保留），支持模糊搜索、正则、按来源应用/标签过滤、片段合并粘贴、星标与自动清理（默认 500 条，可调至 1000 或不限）。内置离线文本工具（排序/去重）与 Windows OCR 提取截图文字；AI 功能需用户自备 API key（OpenAI/Gemini/Anthropic/DeepSeek）或本地模型（Ollama/LM Studio）。提供 26 种界面语言与 9 个主题，经 WinGet/安装包/Microsoft Store 分发，数据本地存储、不上传使用统计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可搜索剪贴历史：容错搜索、正则、标签过滤、按来源应用过滤，重启后保留
- 右键截图用 Windows OCR 离线提取文字，Alt+T 菜单提供离线文本变换
- BYOK AI：OpenAI/Gemini/Anthropic/DeepSeek API key 或 Ollama/LM Studio 本地模型，支持图像理解
- 密码掩码、按应用排除保存、本地不加密数据库存储，26 种语言 9 主题

## 适用场景

- 找回上周复制过的命令或文本片段并快速粘贴
- 给剪贴内容打标签分类，按 #标签检索素材
- 从截图离线提取文字，或离线排序/去重文本
- 用自己的 API key 或本地模型翻译、总结剪贴内容

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L17: I missed Paste when I moved from Mac to Windows, so I built Beetroot, a free, open-source clipboard manager for Win
> L63: For translations, summaries or your own prompts, set up a model in **Settings > AI**. Bring your own API key for Op

## 星数曲线

```mermaid
xychart-beta
    title "mnardit/beetroot-releases 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 188 --> 371
    line [203, 204, 205, 206, 207, 206, 207, 208, 211, 212, 264, 312, 334, 338, 343, 348, 356]
```

2026-12-01 203 → 2026-12-30 356（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `437cf1d999e6` · [字段定义](../../DATASET.md)*
