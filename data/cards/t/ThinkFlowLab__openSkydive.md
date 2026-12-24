# ThinkFlowLab/openSkydive

⭐ 277 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ThinkFlowLab/openSkydive) · [官网](https://thinkflowlab.ai/openskydive/) · 组织维护 · 中文 README

**开源桌面代理：语音/文本/MCP 控制桌面操作，支持任意模型**

跨 macOS、Windows、Linux 的桌面代理：用户说出或输入任务后，代理在应用中代为点击和输入。提供安装包，含 SHA256 校验、--doctor 自检命令、Demo 模式与快捷键唤起。模型可接 OpenRouter、OpenAI 或经 Ollama/LM Studio 的本地模型；Claude Code、Codex、Cursor 等 MCP 客户端可通过其 MCP server 驱动。安全机制包括付款/删除等操作前询问、触碰鼠标暂停、Esc 两次停止。Mac 构建未经公证，Windows 安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音、文本或 MCP 三种方式下达桌面任务
- 支持 OpenRouter/OpenAI 云模型与 Ollama/LM Studio 本地模型
- 提供 --doctor 配置自检与 SHA256 下载校验
- 敏感操作前询问、鼠标触碰暂停、Esc×2 停止

## 适用场景

- 让代理代我填写和提交表单、归档邮件
- 用本地模型驱动桌面自动化，避免屏幕内容上传云端
- 通过 Claude Code 等 MCP 客户端远程下达桌面任务
- 口述指令边干别的事，代理完成前会先问我

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **openSkydive is a free desktop agent for macOS, Windows and Linux.** Say or type a task, and an agent clicks
> L8: and types through your apps to do it. Use any model, including one that runs on your own computer with Ollama
> L9: or LM Studio. Claude Code, Codex, Cursor and other MCP clients can drive it too.

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/openSkydive 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 303
    line [12, 91, 126, 142, 166, 214, 244, 277]
```

2026-12-17 12 → 2026-12-24 277（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `01c29e7e22dd` · [字段定义](../../DATASET.md)*
