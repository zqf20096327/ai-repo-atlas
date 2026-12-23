# 1mrnewton/cutlass

⭐ 116 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/1mrnewton/cutlass) · [官网](https://cutlass.sh) · 个人维护 · 中文 README

**开源时间线视频编辑器，内置可对话的剪辑助手**

Cutlass 是用 Rust 编写的时间线视频编辑器，覆盖轨道剪辑、变速/关键帧、调色、效果转场、文字字幕、跟踪、导出等流程，全部操作也可手动完成。内置 assistant 可用自然语言描述剪辑并直接在时间线上执行，默认连接本机模型运行时（Ollama、llama.cpp server、LM Studio），也可用自有 key 接入云端模型；通过 `cutlass mcp` 以 stdio 暴露工具给任意 MCP 客户端。编解码器为仓库内 Rust 自研，不捆绑 FFmpeg。提供各平台安装包，也可从源码构建；部分 AI 功能仅限桌面端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言剪辑助手，每次修改为一个 undo 步骤
- 默认本地模型运行时（Ollama/llama.cpp server/LM Studio），提示词不出本机
- `cutlass mcp` 将剪辑工具以 MCP stdio 服务暴露
- 自研 Rust 编解码器（H.264/HEVC/AV1/ProRes 等），不捆绑 FFmpeg

## 适用场景

- 在本地离线环境下剪辑视频并生成字幕
- 用自然语言让助手代为完成时间线剪辑操作
- 通过 MCP 客户端程序化批量创建和编辑视频项目

## 场景标签

 · 领域:视频编辑/桌面创作工具

## 证据(README 行号)

> L22: Cutlass is a timeline video editor. Bring in footage, sound and pictures, cut them on tracks, add text, effects and
> L67: ## The assistant
> L71: - **It runs on your machine.** By default the assistant talks to a model runner on your own computer, such as Ollam
> L76: - **Other agents can drive Cutlass too.** `cutlass mcp` serves the same tools over stdio with no window, so Claude 

## 星数曲线

```mermaid
xychart-beta
    title "1mrnewton/cutlass 星数(近 18 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 83 --> 119
    line [86, 87, 88, 89, 91, 94, 95, 96, 98, 100, 102, 103, 105, 107, 108, 110, 112, 116]
```

2026-11-30 86 → 2026-12-23 116（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fc3ff51c5b54` · [字段定义](../../DATASET.md)*
