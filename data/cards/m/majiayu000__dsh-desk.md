# majiayu000/dsh-desk

⭐ 20 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/majiayu000/dsh-desk) · [官网](https://www.dshdesk.com) · 个人维护 · 中文 README

**DeepSeek Harness 的可安装桌面发行版：免 Node.js 即装即用**

用 Tauri 2 打包的 DeepSeek Harness 桌面发行版，内置固定版本的 Node 24 与 Harness runtime，用户无需安装 Node.js 或使用终端。提供随机 loopback 端口与启动 token 的健康检查、独立 DSH_HOME 数据目录、插件安装前的来源/integrity/生命周期脚本审查与失败回滚，并通过每日自动测试公开记录对上游 Harness 版本的兼容状态。支持 macOS（签名公证）、Windows（未签名 Alpha）与 Linux 安装包，自身代码为 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置固定 Node 24 与 Harness runtime，普通用户无需安装 Node 或敲命令
- 插件安装前审查来源、integrity 与生命周期脚本，失败后恢复原 Profile
- 每日自动测试固定版本与 npm latest 候选，公开兼容矩阵
- macOS 安装包经 Developer ID 签名与公证

## 适用场景

- 不想配置 Node.js/npm/终端就想使用 DeepSeek Harness
- 需要固定 Harness 版本与独立数据目录的桌面使用环境
- 安装插件前核查其来源与脚本安全性

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L38: DeepSeek Harness 已经拥有 Agent runtime、Web UI、会话、工具、审批、设置和插件协议。DSH Desk 不复制这些业务能力，只负责桌面产品必须可靠拥有的部分：
> L40: - 固定并携带 Node 24 与下方记录的 Harness runtime，普通用户不安装 Node、不敲命令；
> L87: |DSH Desk|Tauri 2 + 系统 WebView|不修改|固定、离线、应用私有|runtime 页面无 Tauri IPC，只允许精确 origin|

## 星数曲线

```mermaid
xychart-beta
    title "majiayu000/dsh-desk 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-31", "2027-01-01"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-12-02 18 → 2027-01-01 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `183e4f426201` · [字段定义](../../DATASET.md)*
