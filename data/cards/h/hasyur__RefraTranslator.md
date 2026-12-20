# hasyur/RefraTranslator

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/hasyur/RefraTranslator) · [官网](https://github.com/hasyur/RefraTranslator/releases) · 个人维护 · 中文 README

**给游戏玩家实时翻译屏幕日英文并叠加中文译文**

Windows 桌面工具：通过 DXcam 捕获屏幕区域，用 GPU OCR（PaddleOCR）识别画面中的日文或英文，调用本地翻译模型（Hy-MT2 1.8B）或外部 API 生成中文，以覆盖层显示在原文字附近。提供 PySide6/Qt Quick 构建的工作台，支持按游戏保存配置、三种 OCR 触发方式、术语表与翻译缓存。不注入或修改游戏进程。仅支持 Windows 10/11 x64 与 NVIDIA CUDA 显卡，无 CPU 回退；当前为 Alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 屏幕捕获 + GPU OCR + 本地翻译模型的实时译文覆盖层
- 三种 OCR 触发方式：原生整区、动态 ROI（默认）、鼠标停稳触发
- 可选接入 OpenAI-compatible 外部翻译 API，本地与云端可切换
- 每游戏独立配置：捕获区域、术语表、翻译缓存与人工修正按游戏保存

## 适用场景

- 玩日文/英文游戏时实时看懂字幕、对白和菜单
- 直播或录制时叠加中文译文（支持 OBS 浏览器覆盖层）
- 为特定游戏维护术语表和手动修正译文

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: RefraTranslator 是一款 Windows 游戏屏幕翻译工具：它自动识别画面中的日文或英文，并把中文译文显示在原文字附近。
> L74: |三种 OCR 触发方式|原生整区识别、默认的动态 ROI 局部识别，以及鼠标移动并停稳后的一次性按需识别。|
> L76: |外部翻译服务|可选接入 OpenAI-compatible API，自行配置服务地址、密钥和模型。|

## 星数曲线

```mermaid
xychart-beta
    title "hasyur/RefraTranslator 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-18 18 → 2026-12-20 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `45f7c7154d6d` · [字段定义](../../DATASET.md)*
