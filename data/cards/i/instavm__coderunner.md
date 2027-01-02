# instavm/coderunner

⭐ 907 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/instavm/coderunner) · [官网](https://instavm.io) · 组织维护

**本地运行的个人 AI 助手，自带沙盒虚拟机执行任务**

运行在用户自己 Mac/Linux 上的 AI 助手：设置时按芯片与内存自动挑选本地模型，任务在带桌面和 Chrome 的 Linux VM 沙盒中规划、浏览、运行代码，用户可观看并接管桌面。内置文件索引与语义+关键词混合搜索，索引在本机进行。沙盒通过带鉴权的 MCP 服务器对外提供服务，Claude Code、Codex 等客户端可在其中运行代码或调用文件搜索工具。支付、发送等敏感操作需人工批准，可配置网络为仅代理或无网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按硬件自动选择本地模型，推理与文件索引默认本地运行
- Linux VM 沙盒可观看、可接管，支持资源/挂载/网络隔离配置
- 文件搜索以 MCP 工具形式提供给 Claude Code、Codex、Gemini CLI 等客户端
- 敏感操作人工批准，密码/2FA/CAPTCHA 不代输

## 适用场景

- 让助手在本机沙盒里做网页调研并生成带来源的 PDF 报告
- 分析本地 CSV 并生成图表
- 为 Claude Code 等编码代理提供本地文件语义搜索
- 索引本机文档、笔记、邮件并在 ⌘K 中检索

## 场景标签

`AI 助手` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L4: # CodeRunner: a private AI assistant with its own sandboxed computer
> L6: CodeRunner runs on your own computer. It picks a local model that suits your machine, does tasks on its own Linux co
> L101: **Tasks.** You ask in the app. The assistant plans, browses and runs code on its own computer, a Linux VM with a d

## 星数曲线

```mermaid
xychart-beta
    title "instavm/coderunner 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-16", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 902 --> 908
    line [903, 904, 905, 906, 907, 907]
```

2026-12-04 903 → 2027-01-02 907（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `158c26fa2da9` · [字段定义](../../DATASET.md)*
