# designloves2/AI-One-Studio-Canvers

⭐ 4 · TypeScript · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/designloves2/AI-One-Studio-Canvers) · 个人维护

**连接 ComfyUI 的节点画布 Web 前端，生成图像/视频/音乐**

React + TypeScript 编写的节点卡片画布 Web 应用，作为 ComfyUI-TJ_NODE_STUDIO_ONE 的前端；实际生成由已安装该节点包的 ComfyUI 后端 API 处理。用户在画布上添加卡片、连线、运行，产出图像、视频与音乐；另提供 LLM 节点与提示词增强、Live Canvas 对话式编辑、模型下载管理器，以及 MCP 服务器供 Claude Code 调用。运行需 Node.js 18+ 与 ComfyUI；Windows/macOS 提供桌面应用，Windows 支持本地或远程连接 ComfyUI，macOS 桌面版仅支持远程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点卡片画布：卡片连线运行，生成图像/视频/音乐并随画布保存
- LLM 四种后端：本地 GGUF(llama.cpp)、ComfyUI TextGenerate、OpenRouter、OpenAI 兼容自定义地址
- Live Canvas 对话式读改画布与 v2.8 制作模式（策划案、分镜提示词、剪辑拼接）
- 内置 MCP 服务器，可从 Claude Code 执行生成与画布运行

## 适用场景

- 通过画布连线编排 ComfyUI 的图像生成与编辑流程
- 用节点卡片批量生成多镜头视频并自动拼接
- 在 ComfyUI 上生成带风格与歌词的音乐或翻唱
- 通过 Claude Code 等 MCP 客户端驱动生成与画布构建

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: 노드 캔버스로 이미지를 만드는 웹 화면(프론트엔드)입니다.
> L4: **생성·LLM 같은 실제 작업은 전부 ComfyUI-TJ_NODE_STUDIO_ONE 가 설치된 ComfyUI(백엔드 API)** 가 처리하고,
> L11: 1. ComfyUI에 `ComfyUI-TJ_NODE_STUDIO_ONE`, `ComfyUI-TJ_NODE` 를 설치하고 ComfyUI를 켭니다 (기본 주소 `127.0.0.1:8188`).


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `581968792147` · [字段定义](../../DATASET.md)*
