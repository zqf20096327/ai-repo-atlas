# MntDew1031/fusion

⭐ 8 · Swift · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/MntDew1031/fusion) · [官网](https://getfusionstack.com) · 个人维护

**面向本地模型的本地优先 AI 代理桌面/网页应用**

Fusion 是一个本地优先的代理客户端，连接用户自有的模型服务器（Ollama、llama.cpp、LiteLLM 及 OpenAI 兼容端点），读取项目文件、审查变更、在 diff 中审阅并应用文件编辑，工具调用与终端命令需用户逐一批准。提供 Side Chat 问答与模型设置界面。分发形态为 Mac DMG（1.0 Beta 3，macOS 14+）、Windows 安装包、Linux AppImage/.deb（Early Preview）、Docker Compose 自托管 Web 版。源码可用但附带 Commons Clause 商业限制条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 连接 Ollama、llama.cpp、LiteLLM 等自控的 OpenAI 兼容模型服务器
- 文件编辑以 diff 形式审阅后应用，工具调用与终端命令需批准
- 支持 Mac/Windows/Linux/Web 四端，Web 版可 Docker Compose 自托管
- 可用自有 ChatGPT/Codex 或 Anthropic 账号接入 Codex/Claude Code CLI

## 适用场景

- 在本地运行开源模型做项目代码问答与变更审查
- 团队自托管 Web 版供浏览器/手机访问
- 在受控模式下让代理执行文件编辑与终端命令

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L9: A local-first agent for local models.
> L15: - Connect to Ollama, llama.cpp, LiteLLM, or another OpenAI-compatible model server you control. On Mac, the provide
> L16: - Ask about a project and review proposed file edits in a diff before applying them.

## 星数曲线

```mermaid
xychart-beta
    title "MntDew1031/fusion 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 9
    line [5, 6, 7, 8, 8]
```

2026-12-13 5 → 2027-01-02 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3b2351736034` · [字段定义](../../DATASET.md)*
