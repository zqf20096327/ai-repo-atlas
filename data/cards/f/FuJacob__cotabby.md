# FuJacob/cotabby

⭐ 1,174 · Swift · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/FuJacob/cotabby) · [官网](https://cotabby.app) · 个人维护

**macOS 全局本地 AI 自动补全工具：任意输入框补全文字**

面向 macOS 的开源本地 AI 自动补全工具：在几乎所有文本框中于光标旁以灰色显示建议，按 Tab 接受、反引号接受整句、Esc 关闭；默认在设备上生成建议，无账号无遥测。提供三种生成引擎——Apple Intelligence 内置模型、本机下载的 GGUF 开源模型（经 llama.cpp 运行 base 模型）、OpenAI 兼容端点（含本机 Ollama）。另支持 emoji 插入、宏命令与错别字修正。要求 macOS 14 及以上；密码字段不生成建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 macOS 几乎任意文本框生成 AI 补全建议
- 三种引擎：Apple Intelligence、本机 GGUF 模型（llama.cpp）、OpenAI 兼容端点
- 提供 4 个可选模型（0.8B 至 4B 量化版本）并可加载自定义 .gguf 文件
- 附带 emoji 插入、宏命令与错别字修正功能

## 适用场景

- 写邮件、Slack 消息时获得逐词补全
- 隐私敏感用户希望文字全部留在本机处理
- 通过宏快速插入日期、单位换算等常用内容

## 场景标签

`代码生成` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L7:  Open-source, local-first AI autocomplete for macOS.
> L18: Cotabby adds AI autocomplete to almost any text field on your Mac. Suggestions appear in gray next to your cursor a
> L75: Cotabby can generate suggestions in three ways, and you can switch at any time:

## 星数曲线

```mermaid
xychart-beta
    title "FuJacob/cotabby 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 1130 --> 1178
    line [1134, 1137, 1140, 1144, 1145, 1148, 1155, 1153, 1152, 1157, 1160, 1161, 1163, 1162, 1163, 1164, 1166, 1167, 1168, 1173, 1174]
```

2026-12-03 1,134 → 2027-01-01 1,174（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0387c98c5176` · [字段定义](../../DATASET.md)*
