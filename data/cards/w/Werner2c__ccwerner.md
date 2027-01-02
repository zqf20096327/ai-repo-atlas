# Werner2c/ccwerner

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Werner2c/ccwerner) · 个人维护 · 中文 README

**面向 ComfyUI 本地生图用户的 Windows 桌面 AI Agent**

以 ComfyUI 本地生图与图像编辑为特化场景的 Windows 桌面 Agent，基于 LangChain v1、LangGraph、Tauri 2、React 19 与 Python sidecar 构建。提供流式对话、工具调用、上下文自动压缩、运行取消与交付物卡片；核心机制包括 AstrBot 风格技能与 manifest 插件的装前校验、运行期能力代理与权限审计，以及本地 LLM 与 ComfyUI 共用 GPU 的仲裁器（LLM 调用与生图排队互斥）。文档声明 Python 插件 worker 不是操作系统级沙箱。产品基线 v1.3 已冻结，Windows 提供安装包，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 与 ComfyUI 共用全局 GPU 仲裁器，生图前等待 LLM 调用结束
- AstrBot 风格技能 zip 与插件 manifest 的装前校验、能力代理与审计
- ComfyUI 原生 FIFO 队列批量出图，支持任意 API 格式 workflow JSON
- 运行期权限分级：允许一次 / 本会话 / 工作区 / 拒绝

## 适用场景

- 在小显存机器上协调本地 LLM 与 ComfyUI 出图
- 通过对话让 Agent 规划并批量生成海报类图像
- 以带权限审计的方式安装和使用技能/插件

## 场景标签

`图像生成` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: CCWerner 是一个以 ComfyUI 本地生图与图像编辑为垂直特化场景的 Windows 桌面 AI Agent，基于 LangChain v1、LangGraph、Tauri 2、React 19 与 Python side
> L88: - `create_agent` 工具循环、OpenAI 兼容模型（DeepSeek / 通义兼容网关 / Ollama 等）、流式文本事件
> L104: - 本地 LLM 与 ComfyUI 共用全局 GPU 仲裁器：每次 LLM 调用持有租约；ComfyUI 生图前等待 LLM 调用结束、

## 星数曲线

```mermaid
xychart-beta
    title "Werner2c/ccwerner 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7686f0def3a5` · [字段定义](../../DATASET.md)*
