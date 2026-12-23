# badhope/spark

⭐ 37 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/badhope/spark) · [官网](https://badhope.github.io/spark/) · 个人维护 · 中文 README

**自托管的浏览器原生 AI 编码应用：一套 agent 循环跑多端**

Spark 1.5 是一个可自托管的浏览器原生 AI 编码应用，同一 agent 后端服务于 Web 工作台、CLI/TUI、桌面 shell、IDE 桥接和 ACP/A2A 端点。它可读写代码、运行命令与测试、检查 diff、回滚回合、连接 MCP 服务器、加载 Skills 与提示词、使用项目记忆与知识库、生成/编辑图片，并可通过手机配对令牌继续会话。内置真实 PTY 终端与 Playwright 浏览器视口；模型接入走 OpenAI 兼容端点，含 18 个 provider 预设。默认全局自动批准，但 deny 规则、保护路径与沙箱仍生效。源码以 PolyForm 非商业许可发布，商业使用需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 agent 后端支持 Web/CLI/桌面/IDE/ACP/A2A 多入口
- MCP 服务器管理与 MCP Registry 浏览、工具 allowlist glob 配置
- 回合级 checkpoint：文件与会话一起回滚，中断可恢复
- admin/member 双角色账户与一次性配对码的远程设备令牌

## 适用场景

- 自托管一个可从手机继续对话的编码 agent
- 在浏览器工作台内跑命令、看 diff、操作内置浏览器页面
- 通过 MCP 与 Skills 扩展 agent 能力而不改核心代码

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: Spark 1.5 is a browser-native, self-hostable AI coding application: the same agent runs in the Web workbench, CLI/T
> L101: - **One agent, several entry points.** The same backend serves Web, CLI/TUI, desktop shell, IDE bridges and ACP/A2
> L108: - **Model choice is a configuration, not a code path.** 18 provider presets plus any OpenAI-compatible endpoint; m

## 星数曲线

```mermaid
xychart-beta
    title "badhope/spark 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-12-18", "2026-12-23"]
    y-axis "stars" 29 --> 40
    line [30, 38, 39, 37, 37]
```

2026-11-24 30 → 2026-12-23 37（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cee0bfcf4e21` · [字段定义](../../DATASET.md)*
