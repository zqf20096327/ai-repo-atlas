# agent0ai/agent-zero

⭐ 20,262 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/agent0ai/agent-zero) · [官网](https://agent-zero.ai) · 组织维护

**给用户一个带完整 Linux 沙盒工作环境的开源 AI Agent**

开源 AI Agent 框架，为 Agent 提供独立 Linux 工作空间：通过终端、浏览器和桌面应用执行研究、写代码、处理文档等任务。运行在 Docker 沙盒内，支持通过 Launcher Host access 或 A0 CLI 连接本地文件。提供 Web UI、Canvas 面板（内嵌浏览器/文档编辑器/XFCE 桌面）、Plugin Hub 扩展机制、多 Agent 协作、Time Travel 快照回滚。支持接入云厂商 API key、AI 账号登录或本地模型服务器，区分 Main model 与 Utility model。提供 A0 Launcher 桌面安装器与 A0 Install 脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.5 天,年发版 40,58 位贡献者
- 涨星:近 1 天 **+12**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 6,331(76 个 release)
- 平台:WINDOWS / MACOS / LINUX / WEB · 协议:MCP

## 能力要点

- Agent 拥有完整 Linux 工作空间：终端、浏览器、XFCE 桌面应用（含 Blender/LibreOffice）
- Canvas 面板支持网页元素标注、Markdown 实时协同编辑、LibreOffice 文档协作
- Plugin Hub 社区插件体系，支持通过插件或 MCP 添加工具与集成
- Time Travel 工作区快照对比与回滚，Multi-Agent 任务分派协作

## 适用场景

- 让 AI 在沙盒中检查代码库、做局部修改并运行测试
- 浏览网页并标注元素，迭代设计或本地 Web UI
- 与 Agent 协同编辑文档、电子表格和演示文稿
- 通过终端 A0 CLI 让 Agent 操作本地机器上的文件与浏览器

## 场景标签

`Agent 框架` `编码 Agent` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L4: ### Give your agent a full Linux computer.
> L6: Agent Zero is an open-source AI agent with its own Linux workspace. It can research, write code, create and work wit

## 星数曲线

```mermaid
xychart-beta
    title "agent0ai/agent-zero 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20024 --> 20278
    line [20045, 20055, 20062, 20071, 20082, 20093, 20098, 20103, 20109, 20116, 20135, 20148, 20168, 20180, 20187, 20192, 20208, 20211, 20212, 20226, 20232, 20240, 20241, 20252, 20254, 20257, 20257]
```

2026-12-04 20,045 → 2027-01-02 20,257（+212）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ec07dc046ecc` · [字段定义](../../DATASET.md)*
