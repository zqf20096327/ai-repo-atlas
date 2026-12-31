# Ir2O5/cocode-desktop

⭐ 7 · JavaScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Ir2O5/cocode-desktop) · [官网](https://cocode.one) · 组织维护 · 中文 README

**多引擎桌面 AI Agent 客户端，统一管理 Codex/Claude/Gemini 会话**

基于 Electron 43 的桌面智能体客户端，将 Codex、Claude、Gemini 命令行引擎按家族接入原生通道，集成权限沙箱、代码与办公文档预览、内置浏览器和 CoBot 多角色协作。切换引擎时自动提取对话摘要与文件清单以衔接上下文；所有通道的 Shell 执行统一收口到 Codex 跨平台沙箱。以安装包（macOS/Windows/Linux）和源码快照发布，采用 source-available 许可，非 OSI 开源，不含服务端代码与预编译引擎二进制；正常发起对话需自备 codex 可执行文件或配置 API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按模型家族接入 Codex、opencode、Gemini CLI 三条原生通道，跨引擎切换时摘要交接上下文
- 统一三档权限沙箱（只读/默认权限/完全访问），基于 macOS Seatbelt、Linux 命名空间与 Windows 受限令牌
- 内置纯 JS office-runtime（Word/Excel/PPT/PDF 读写）与离线 whisper-tiny 语音输入，无需本机预装 Python 或 Office
- 支持 MCP 服务器热加载、CoBot 定时调度与 Git Worktree 会话隔离

## 适用场景

- 在同一窗口内切换不同模型家族进行编程与文档办公
- 为 AI Agent 的命令执行设置统一沙箱与审批策略
- 创建多个 CoBot 处理定时任务与群聊协作

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L28: CoCode 是一个基于 Electron 的桌面智能体客户端。它把 Codex、Claude、Gemini 等命令行智能体引擎、跨平台权限沙箱、代码与办公文档预览、内置浏览器以及多角色协作（CoBot）集成到同一个窗口里，减少在
> L86: 不同模型对工具调用格式和上下文结构有各自习惯，CoCode 按模型家族接入对应的原生运行时，并在切换引擎时自动处理衔接：
> L111: - **外部连接器与插件**：支持本地 stdio 或 Streamable HTTP 协议的 MCP 服务器热加载、基于 `@wecom/cli` 的企业微信扫码接入，以及沙箱隔离的 DeepSeek Harness 插件运行

## 星数曲线

```mermaid
xychart-beta
    title "Ir2O5/cocode-desktop 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 3 --> 8
    line [4, 5, 6, 7, 7]
```

2026-12-10 4 → 2026-12-31 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `677b8695551c` · [字段定义](../../DATASET.md)*
