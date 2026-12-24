# Lukshys/chatgpt-comfyui-bridge

⭐ 6 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Lukshys/chatgpt-comfyui-bridge) · 个人维护

**把自有 ComfyUI 工作流接入 ChatGPT/Codex 生成图像的 Windows 桥**

运行于 Windows 本机的 MCP 桥接服务：用户在 Setup 中选定自有 ComfyUI 工作流的提示词输入字段与 Save Image 输出节点后，可在 ChatGPT Chat/Work 或本地 Codex 对话中直接请求图像，由本机 ComfyUI 完成渲染。每次生成分配唯一 job ID，支持进度查询、断线后按 ID 取回图像并做 SHA-256 校验；客户端共享一条队列，活跃上限为 3。依赖本地已运行的 ComfyUI 安装与 Python 3.12，经 Secure MCP Tunnel 连接 ChatGPT，不产生付费 OpenAI 推理调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 复用用户自有 ComfyUI 工作流、模型与自定义节点
- 每次渲染分配唯一 job ID，支持断线重连后按 ID 取回图像并 SHA-256 校验
- 手机端通过 ChatGPT 移动应用发起请求，渲染在 Windows PC 完成
- 单队列调度，活跃任务上限为 3，retry key 保持请求一致

## 适用场景

- 在 ChatGPT 对话中直接调用自己搭建的 ComfyUI 工作流出图
- 用手机上的 ChatGPT 远程请求家里 PC 的 ComfyUI 生成图像
- 在本地 Codex 工作流中触发 ComfyUI 渲染并跟踪任务状态

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: Use a workflow from your own ComfyUI installation in an MCP client. Keep ComfyUI on your Windows PC. Choose the work
> L40: MCP is the protocol a conversation uses to ask the bridge to run a tool. The bridge changes mapped inputs in a copy
> L56: - Windows x64, Python 3.12, a local running ComfyUI installation, and a workflow with a literal text input and stan

## 星数曲线

```mermaid
xychart-beta
    title "Lukshys/chatgpt-comfyui-bridge 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-18 5 → 2026-12-24 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9e74b3909eed` · [字段定义](../../DATASET.md)*
