# Rowe1104/Octact

⭐ 41 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Rowe1104/Octact) · 个人维护 · 中文 README

**把 Windows/Linux 主机接入 AI agent 的多机远程控制与 MCP 服务器**

用 Go 编写的多主机远程控制与 MCP 服务器，覆盖 Windows 与 Linux，提供桌面版与无头 CLI 两种形态。通过主机配对码将受信机器注册为统一主机列表，agent 经 24 个 MCP 工具查询主机、执行命令、传输文件、管理进程、终端、TCP 隧道并操作桌面窗口；另带 5 个可选 Skills 指导工作流与 5 个内置 prompt。网络走 TLS 1.3，局域网优先并内嵌 EasyTier 组网，无需官方云账号。审计日志记录每次操作；不提供逐操作审批或目录限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 24 个 MCP 工具、3 个资源、1 个资源模板、4 个 prompt、5 个可选 Skills
- 桌面安装包含离线 OCR（gui_ocr，basic/enhanced 双模式），静态 CLI 不含
- 内嵌 EasyTier 组网，局域网优先，无需云账号，双向配对
- 可读审计日志记录来源、方向、目标、操作与结果

## 适用场景

- 让 agent 在 Linux 上跑构建并回看日志、在 Windows 应用中检查结果
- 用主机别名在多台 Windows/Linux 机器间分发构建与测试
- 通过 MCP 操作授权桌面窗口并离线识别窗口内中英文文本
- 脚本化远程诊断服务、查看日志与文件传输

## 场景标签

`GUI 自动化` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L15:  MCP Compatible
> L34: |**Octact**|**Work across Windows and Linux by host alias**|**Desktop, headless CLI, 24 MCP tools and 5 optional Sk
> L36: **MCP** lets an assistant query hosts, transfer files and operate available windows. The **CLI** lets you check the

## 星数曲线

```mermaid
xychart-beta
    title "Rowe1104/Octact 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28 --> 42
    line [29, 40, 41, 41]
```

2026-12-30 29 → 2027-01-02 41（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b1d5ec58e73a` · [字段定义](../../DATASET.md)*
