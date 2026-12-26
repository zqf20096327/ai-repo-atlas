# Acly/comfyui-tooling-nodes

⭐ 685 · Python · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/Acly/comfyui-tooling-nodes) · 个人维护

**让外部工具把 ComfyUI 当后端的节点与 API 扩展**

为 ComfyUI 提供一组面向外部工具集成的自定义节点与 HTTP/WebSocket API 扩展：通过 base64 或 RAM 缓存直接收发图像，避免文件系统上传/下载的多步流程；提供区域注意力遮罩、图像分块拆分与合并、本地翻译、NSFW 过滤节点，以及模型信息查询、翻译接口和模型上传等 API 端点。以 git clone 放入 ComfyUI custom_nodes 目录的方式安装，重启 ComfyUI 后生效。面向开发外部图像工具的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- base64/RAM 缓存直接收发图像，避免文件系统中转
- 区域注意力遮罩节点支持任意数量图像区域
- 分块拆分/合并节点支持按 tile 生成独立工作流
- HTTP API 扩展：模型信息检测（含 GGUF/SVDQuant 量化）、翻译、模型上传

## 适用场景

- 在外部工具中直接调用 ComfyUI 生成与返回图像
- 大图分块处理以减少 VRAM 占用
- 对图像提示词做多语言混合输入与本地翻译

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Provides nodes and API geared towards using ComfyUI as a backend for external tools.
> L14: ComfyUI exchanges images via the filesystem. This requires a
> L299: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "Acly/comfyui-tooling-nodes 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 682 --> 687
    line [683, 684, 685, 684, 685, 686, 685, 684, 686, 685, 686, 685, 685]
```

2026-11-27 683 → 2026-12-26 685（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `951c33eb8a8d` · [字段定义](../../DATASET.md)*
