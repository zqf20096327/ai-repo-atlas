# siloar/fast-host-mcp

⭐ 4 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/siloar/fast-host-mcp) · 个人维护 · 中文 README

**让 Gemini 在后台零审批操控 macOS/Windows 桌面与浏览器的 MCP 套件**

一套本地优先的 MCP 工具集，将主机能力封装为 11 个聚合工具（后台浏览器 ego、桌面 GUI cua、离线 OCR gui、终端 sh/py、文件与记忆 fs、批处理 batch 等）供 Gemini 及其他 MCP 客户端调用，支持 macOS 与 Windows 10/11 双端原生实现。通过本地 0-Hop 通道与双端自动审批守护减少权限弹窗；提供项目控制面、原生侧边栏、文件快照回滚、高危命令拦截与回环 dashboard；默认纯本地模式，可按需开启 OAuth 2.1 云端网关实现多机协同。安装依赖 git clone 后运行各平台一键部署脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个跨平台 MCP 聚合工具：后台浏览器、桌面 GUI、离线 OCR、Shell/PTY、文件与记忆等
- 双层零审批方案：本地 0-Hop MCP 通道 + macOS/Windows/浏览器扩展三端自动审批守护
- 安全兜底：项目目录边界、Seatbelt 沙盒、SHA-256 乐观锁与一键 rewind 回滚、高危命令 14 秒弹窗
- 可选 OAuth 2.1 云端网关与 Mac/Windows 双机协同（@host/@win-host/@Online）

## 适用场景

- 让 AI 代理在后台运营 X/B站自媒体等浏览器任务，不占用前台
- Mac 与远程 Windows GPU 工作站双机联动调度推理与训练
- 多项目并行开发时隔离上下文、审计文件变更并随时回滚

## 场景标签

`浏览器自动化` `GUI 自动化` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L101:  - **macOS**：`Gemini.app` 直挂本地 `http://127.0.0.1:8788/mcp`（`@host`），配合 gateway/gemini_rpc_bridge.py（`:8899`）首轮自动注入

## 星数曲线

```mermaid
xychart-beta
    title "siloar/fast-host-mcp 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5269eac4d25e` · [字段定义](../../DATASET.md)*
