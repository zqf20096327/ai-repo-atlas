# rvion/comfy-ts

⭐ 29 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/rvion/comfy-ts) · 个人维护

**ComfyUI 工作流的 TypeScript SDK：用类型安全代码运行生成管线**

以 TypeScript 编写 ComfyUI 工作流的 SDK 工具集，附 CLI、TUI、web 面板与 86 个示例工作流。核心机制为代码生成：读取用户的 ComfyUI 主机对象信息，生成包含该主机真实模型/节点字面量类型的 sdk.d.ts，错误图在编译期报错。支持 Bun 与 Node ≥20 运行，可发布为 HTTP 服务供前端/curl/n8n 调用，可连接本地、租用 GPU 或 Comfy Cloud 主机，输出支持内存驻留（ephemeral outputs）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- codegen 读取自身主机生成完整类型 SDK，节点/模型名自动补全
- 86 个现成工作流覆盖 50 个模型家族（SDXL、Wan video、ACE-Step 等）
- SaveImageWebsocket 一等公民：输出仅驻内存，本地保存可选
- vars 机制把工作流模块转为带旋钮的小应用，TUI/web 面板渲染 UI

## 适用场景

- 在代码中以类型安全方式编排并运行 ComfyUI 图像/视频/音频生成工作流
- 把工作流以 HTTP 服务暴露给前端或 n8n 调用
- 让 AI agent 通过 CLI 生成图像等内容
- 同一代码库管理多台 ComfyUI 主机的类型化工作流

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L9: Write ComfyUI workflows in TypeScript, then run them from code, one command, a terminal, a browser or an agent. Type
> L127: This is not a ComfyUI type package that someone published once. One command reads YOUR host and writes a full SDK 

## 星数曲线

```mermaid
xychart-beta
    title "rvion/comfy-ts 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-19"]
    y-axis "stars" 10 --> 30
    line [11, 22, 24, 25, 26, 27, 28, 29, 29]
```

2026-11-20 11 → 2026-12-19 29（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `466b3efb0cd5` · [字段定义](../../DATASET.md)*
