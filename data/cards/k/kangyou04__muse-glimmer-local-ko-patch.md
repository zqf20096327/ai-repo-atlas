# kangyou04/muse-glimmer-local-ko-patch

⭐ 17 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kangyou04/muse-glimmer-local-ko-patch) · 个人维护 · 中文 README

**Windows 一键安装 Muse-Glimmer-1.5-30B 本地模型并韩文化 UI 的启动器**

面向 Windows + NVIDIA GPU 环境的打包启动器：通过 install.bat 一次性下载 llama.cpp（Windows CUDA 12.4 版）、选定量化 GGUF 模型与视觉投影文件（mmproj），并在内置 Llama Chat 网页 UI 上应用韩文标签与说明文补丁（73/73 标签、70/70 说明文）。提供 16GB VRAM 优化启动脚本、localhost CORS 限制、推理档位白名单兜底，附带 Chrome/Whale/Edge 侧边栏扩展（聊天、页面/YouTube 摘要、ComfyUI 提示词提取）。仅支持 Windows 10/11 x64，不涉及模型训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- install.bat 一键下载 llama.cpp、量化模型与视觉文件，无需预装 Python
- 内置网页 UI 全量韩文化（73 标签 / 70 说明文 / 32 组件）
- Chrome·Whale·Edge 侧边栏扩展：浏览器操作 agent、YouTube 摘要、ComfyUI 提示词提取
- 16GB VRAM 启动参数（Flash Attention + 视觉投影 RAM 分离）与 100% 本地回环运行

## 适用场景

- 在本地离线运行 Muse-Glimmer-1.5 韩文聊天与图像识别
- 把本地模型接入浏览器侧边栏做页面摘要和网页操作
- 从网页图片右键提取 SDXL/FLUX 提示词供 ComfyUI 使用

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Windows PC(NVIDIA GPU)에서 **Meta `Muse-Glimmer-1.5-30B` 무검열(GGUF) + 이미지 인식(`mmproj`) + `llama.cpp b13584`**를 **100% 로
> L5: Python 설치나 별도 사전 설치가 필요 없으며, `install.bat` 더블클릭 한 번으로 엔진·모델·비전·한글 UI·바탕화면 바로가기까지 한꺼번에 준비됩니다.
> L27: - **100% 로컬·오프라인**: `127.0.0.1:8080` 로컬 루프백 전용으로 동작하며 외부 서버로 대화나 이미지를 보내지 않습니다.

## 星数曲线

```mermaid
xychart-beta
    title "kangyou04/muse-glimmer-local-ko-patch 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 10 --> 18
    line [11, 14, 16, 17, 17]
```

2026-12-23 11 → 2026-12-28 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bd7ca0ffc792` · [字段定义](../../DATASET.md)*
