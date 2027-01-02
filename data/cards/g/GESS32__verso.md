# GESS32/verso

⭐ 6 · Rust · MPL-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/GESS32/verso) · 个人维护 · 中文 README

**本地 GPU 任务队列：让聊天模型与 ComfyUI 等工具共享一块 GPU**

Verso 为本地 AI 与其他工具排布任务队列，使多个引擎共享同一 GPU/CPU，并按引擎归组任务以减少模型重载；需换引擎的任务会等待用户在终端或 Deck 中批准。工具通过 verso.json 清单声明（脚本/HTTP 服务/ComfyUI 工作流），默认在沙箱中运行脚本，支持工具间 pipeline 串联；编码代理（Claude Code/Codex/OpenCode）可经 MCP 接入。Station 装在 Ubuntu 上，Mac 端用 Verso Deck 经局域网或 Tailscale 提交与跟踪任务。目前仅实测过一块 AMD RX 9070 XT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 任务队列规划，减少引擎切换与模型重载
- 工具以 verso.json 清单描述，客户端据此生成表单，脚本默认沙箱运行
- 编码代理经 MCP 使用站点工具，可保留自有模型
- Mac 端 Verso Deck 从菜单栏选工具与文件、跟踪进度

## 适用场景

- 在同一台 Ubuntu 机器上让聊天模型和 ComfyUI 分时共用一块 GPU
- 从 Mac 远程向家用工作站提交 AI 任务并稍后取回结果
- 给终端里的编码代理接入网页搜索、转录等本地工具
- 把多步工具按 pipeline 串联，一次性完成图片/3D 模型等资产生成

## 场景标签

`工作流自动化` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L16: Verso queues jobs for local AI and other tools so they can share one GPU and CPU.
> L49:  Write a tool. Describe a script, an HTTP service or a ComfyUI workflow in <code>verso.json</code>.
> L53:  Give your agent tools. Connect Claude Code, Codex, OpenCode or pi to the station over MCP.

## 星数曲线

```mermaid
xychart-beta
    title "GESS32/verso 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-31 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4befcce4807e` · [字段定义](../../DATASET.md)*
