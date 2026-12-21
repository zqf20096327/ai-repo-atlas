# chengcczzjj/LavaTranslate

⭐ 24 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/chengcczzjj/LavaTranslate) · 个人维护 · 中文 README

**给跨语言聊天用户的截图原位翻译与母语回复工具**

基于 Electron 的截图翻译工具，将译文按原字体大小、颜色、对齐与换行直接覆盖在原文位置。本地运行 PaddleOCR 识别，桌面端可切换云端视觉模型或内置腾讯混元 Hy-MT3-1.8B 经捆绑 llama.cpp 运行时实现完全离线翻译，支持 Vulkan/Metal/CPU 加速与 5 分钟空闲自动释放显存。另提供回复助手（写母语、选语气、回译校验后复制发送）、双击快捷浮窗输入翻译、竖排 CJK 与漫画气泡排版处理。提供 Windows/Android 安装包与 Apple Silicon Mac 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原位翻译保留字体、颜色、对齐与环绕排版，图标与代码 token 不覆盖
- 内置 llama.cpp 运行时 + Hy-MT3-1.8B（Q4_K_M 1.26GB）离线翻译，无需 API key
- PaddleOCR PP-OCRv6 本地识别，DirectML/Metal/CPU 运行
- 回复助手支持语气选择与回译校验

## 适用场景

- 用母语阅读并回复外语聊天、私信与邮件
- 原位翻译外文网页、文档与海报并保留排版
- 翻译竖排日文漫画对话气泡
- 无网络或无 API key 环境下离线翻译截图

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Drag over any part of your screen to translate it in place.
> L69: - **On-device OCR + vision or offline translation.** PaddleOCR PP-OCRv6 runs locally (DirectML GPU with CPU fallbac
> L91: - **One-switch setup, bundled engine.** The installer includes a trimmed `llama.cpp` (`llama-server`, ~12 MB) runti

## 星数曲线

```mermaid
xychart-beta
    title "chengcczzjj/LavaTranslate 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-21"]
    y-axis "stars" 15 --> 25
    line [16, 17, 18, 19, 20, 21, 22, 23, 24, 24]
```

2026-11-22 16 → 2026-12-21 24（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b3f574feac15` · [字段定义](../../DATASET.md)*
