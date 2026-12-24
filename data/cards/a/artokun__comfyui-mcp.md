# artokun/comfyui-mcp

⭐ 1,032 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/artokun/comfyui-mcp) · [官网](https://comfyui-mcp.artokun.io/docs) · 个人维护 · 中文 README

**用任意 LLM 驱动 ComfyUI 的 MCP 服务器与侧栏 Agent 控制面板**

以 MCP 服务器形式连接本地或远程 ComfyUI，提供 38 个工具与 42 个技能，使 Claude Code、Agent Panel 等客户端能用自然语言生成图像/视频/音频、逐节点编写与编辑工作流、管理模型与自定义节点包。自带 4 个自主 Agent（探索/调试/优化/研究）、12 条斜杠命令、3 个 hooks 与 56 个一键安装包，内置 LLM Arena 对各模型打分。运行于 macOS/Linux/Windows，需已装 ComfyUI，通过 npx 运行，也可作为 RunPod GPU 镜像部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 38 个 MCP 工具与 42 个 AI 技能（Flux/WAN/Qwen 等模型指南）
- 自然语言实时编辑 ComfyUI 工作流图并执行渲染
- 支持订阅（Claude/ChatGPT）、Google 登录、Ollama 离线本地模型或任一 OpenAI 兼容端点
- 内置 LLM Arena 按真实 ComfyUI 任务对模型评分

## 适用场景

- 用自然语言让 Agent 搭建并运行 ComfyUI 出图工作流
- 多模型对比后为本地 ComfyUI 挑选合适的 LLM 驱动端
- 自动诊断工作流失败原因并获取修复建议

## 场景标签

`图像生成` `视频生成` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: **The local-first, agent-native control plane for ComfyUI.** An MCP server plus a live sidebar agent that generates
> L19: comfyui-mcp MCP server
> L65: **More than a bridge.** Most ComfyUI MCP servers are thin connectors. They forward a prompt and hand back an image.

## 星数曲线

```mermaid
xychart-beta
    title "artokun/comfyui-mcp 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 944 --> 1040
    line [952, 957, 960, 961, 965, 967, 971, 975, 979, 981, 986, 995, 999, 1002, 1009, 1010, 1012, 1016, 1017, 1020, 1024, 1025, 1029, 1032]
```

2026-11-25 952 → 2026-12-24 1,032（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `adcd20ab78ac` · [字段定义](../../DATASET.md)*
