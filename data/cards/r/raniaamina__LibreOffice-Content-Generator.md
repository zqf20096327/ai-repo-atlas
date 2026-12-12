# raniaamina/LibreOffice-Content-Generator

⭐ 69 · Python · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/raniaamina/LibreOffice-Content-Generator) · 个人维护

**LibreOffice 宏脚本：用 OpenAI/Google AI 生成内容**

一个 Python 宏脚本，嵌入 LibreOffice Writer 使用：选中文本后运行宏，调用 OpenAI 或 Google AI API 生成内容，另支持翻译、长文摘要、内容改进与自定义任务（如解题）。需要先安装 APSO 扩展，配置 .env 存放 API Key，并将脚本复制到 LibreOffice 用户 Scripts/python 目录；Windows 下需注意 Python 版本与 LibreOffice 内置 Python 一致（建议 Python 3.9）。作者仅在 Debian Linux 上测试过，不保证其他平台可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选中文本即调用 OpenAI 或 Google AI 生成内容
- 支持翻译、摘要、内容改进与自定义任务
- 通过 .env 配置 API Key，跨 Linux/Windows/macOS 目录说明

## 适用场景

- 在 LibreOffice Writer 中选中文字让 AI 续写或改写
- 对文档中的长段落一键翻译或摘要
- 在写文档时顺手让 AI 解答问题

## 场景标签

`AI 写作` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: This is simple python macro script for LibreOffice to help you generate content from selected words/sentences with O
> L5: - Generate Content
> L16: - APSO (Alternative Python Script Organizer), get here Apso Gitlab

## 星数曲线

```mermaid
xychart-beta
    title "raniaamina/LibreOffice-Content-Generator 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-12"]
    y-axis "stars" 68 --> 70
    line [69, 69]
```

2026-12-05 69 → 2026-12-12 69（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `402a4d8a9967` · [字段定义](../../DATASET.md)*
