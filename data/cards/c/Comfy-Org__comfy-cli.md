# Comfy-Org/comfy-cli

⭐ 1,074 · Python · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/Comfy-Org/comfy-cli) · [官网](https://docs.comfy.org/comfy-cli/getting-started) · 组织维护

**ComfyUI 的命令行工具：安装、运行与扩展 ComfyUI**

comfy-cli 提供 ComfyUI 的命令行管理：一键安装并启动 ComfyUI 与 ComfyUI-Manager，管理自定义节点（安装/更新/快照/二分），从 CivitAI、Hugging Face 及直链下载模型，并以 JSON 格式向本地 ComfyUI 服务器提交工作流执行。支持通过 --where cloud 将工作流路由到 Comfy Cloud（消耗订阅 credits）；通过 comfy generate 直接调用合作方图像/视频节点。要求 Python 3.10+，跨 Windows/macOS/Linux，支持 pip/pipx/uv tool 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装并启动 ComfyUI，含自定义节点与模型管理
- comfy generate 直接调用 Flux、Ideogram、DALL·E、Kling 等合作方节点，无需工作流 JSON
- --where cloud 将工作流路由到 Comfy Cloud（无本地 GPU 也可运行）
- 每条命令输出结构化 --json 信封，附带可供 Claude/Cursor 使用的 skills

## 适用场景

- 在终端一条命令完成 ComfyUI 安装、启动与版本切换
- 批量管理 ComfyUI 自定义节点与依赖锁定
- 无本地 GPU 时把工作流提交到 Comfy Cloud 执行并取回结果
- 在脚本/Agent 中以 JSON 输出驱动 ComfyUI 工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: comfy-cli is a command-line tool for installing, running, and extending
> L12: generative-media engine. Set up ComfyUI, install custom nodes and models, run
> L26: - 🎬 Run workflows against a local ComfyUI server, including auto-conversion of UI-format JSON

## 星数曲线

```mermaid
xychart-beta
    title "Comfy-Org/comfy-cli 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1022 --> 1078
    line [1044, 1026, 1048, 1047, 1048, 1049, 1051, 1052, 1053, 1054, 1055, 1056, 1058, 1061, 1066, 1067, 1068, 1069, 1070, 1072, 1074, 1074]
```

2026-11-02 1,044 → 2026-12-05 1,074（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `825344788188` · [字段定义](../../DATASET.md)*
