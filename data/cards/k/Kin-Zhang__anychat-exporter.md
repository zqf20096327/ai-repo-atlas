# Kin-Zhang/anychat-exporter

⭐ 10 · TypeScript · MIT · 推送 2026-08-13 · [GitHub](https://github.com/Kin-Zhang/anychat-exporter) · 个人维护

**浏览器脚本：导出多家 AI 聊天对话历史为多格式**

一个 GreasyFork 用户脚本（自 ChatGPT Exporter 修改而来），在浏览器中导出 ChatGPT、Claude、Google AI Studio 与 Gemini 的聊天记录，支持 Text、HTML、Markdown、PNG 截图与 JSON（来自站点 backend-api 原始响应）等格式，并支持批量导出多个会话。默认不包含附件内容，需在设置中开启 Include Attachments。安装前提是先安装 Tampermonkey 扩展，再从 GreasyFork 或 GitHub 安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Text/HTML/Markdown/PNG/JSON 五种导出格式
- 支持批量导出多个会话
- JSON 格式直接取自站点 backend-api 原始内容
- 可选导出附件（文本/PDF/图片等，需在设置中开启）

## 适用场景

- 备份我在各 AI 聊天平台的历史会话
- 把对话导出为 Markdown 存入笔记
- 批量导出多个会话分享给他人

## 场景标签

 · 领域:浏览器工具/数据导出

## 证据(README 行号)

> L3: A GreasyFork script to export the chat history of ChatGPT, Claude, AI Google Studio and Gemini in various formats, i
> L11: <align>Install `Tampermonkey` </align>

## 星数曲线

```mermaid
xychart-beta
    title "Kin-Zhang/anychat-exporter 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6daa584d714c` · [字段定义](../../DATASET.md)*
