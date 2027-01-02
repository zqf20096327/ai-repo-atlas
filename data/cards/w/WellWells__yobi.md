# WellWells/yobi

⭐ 16 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/WellWells/yobi) · [官网](https://apps.microsoft.com/detail/9nnx8prfstc9) · 组织维护 · 中文 README

**Windows/macOS 桌面 AI 应用：聊天、Agent 与定时自动化流程**

Electron 桌面应用，提供三类功能：AI 聊天（可切换模型、改写选中文本、翻译与导出）、执行多步任务的 Agent（搜索、读取数据、调用工具）、以及由 65 种步骤组成的自动化 Flows，支持定时、快捷键、文件落盘、机器人消息等触发器。默认通过操作 Gemini、Claude、ChatGPT、Perplexity、DeepSeek 网站工作，无需 API key；也支持 BYOK。提供 LINE、邮件、日历、Notion、GitHub 等连接器与台湾本地服务接入，流程在本机运行，定时与机器人功能需电脑保持唤醒。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认操作五大 AI 网站，无需 API key；支持 BYOK
- 65 种步骤的可视化 Flows，存储为可导入导出的 .json
- AI 可根据一句话描述生成可编辑的流程
- LINE、邮件、日历、Notion、GitHub、X、YouTube 等连接器与 MCP 服务接入

## 适用场景

- 每天定时汇总 RSS 或 LINE 群消息并发到 Telegram
- 用自然语言让 Agent 读取本机文件、邮件或网页并总结
- 把重复任务保存为定时流程自动执行
- 选中一段文字用快捷键让 AI 改写或翻译

## 场景标签

`工作流自动化` `AI 助手` `聊天机器人` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: **Yobi** brings AI chat, an agent and automated flows to your desktop. Select text and ask with a hotkey, have the 
> L15: By default, Yobi operates the Gemini, Claude, ChatGPT, Perplexity and DeepSeek websites. No API key or API usage ch
> L63: A flow is a chain of steps. Each step's output feeds the next through `{{variables}}`:

## 星数曲线

```mermaid
xychart-beta
    title "WellWells/yobi 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2027-01-01 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `6f11ab83e8b6` · [字段定义](../../DATASET.md)*
