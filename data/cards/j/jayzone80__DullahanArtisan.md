# jayzone80/DullahanArtisan

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/jayzone80/DullahanArtisan) · 个人维护 · 中文 README

**为零依赖 Rust CLI 游戏资产编译器，面向 LLM 作者**

单一二进制（约 2.3 MB）的无头游戏资产编译器：用行式纯文本 DSL（.pal/.mdl/.tex/.ter/.sfx/.kit/.svg）编译出经过校验的 glTF 2.0/GLB、PBR 纹理集、16 位高度图与生物群系权重图、16 位 PCM WAV 及透明 PNG UI 资产。内置软件 PBR 渲染、骨骼/动画叠加、地形与纹理诊断、音频频谱图和 SVG 视觉 QA 预览。README 称其为 LLM 原生设计（无需 MCP 服务器），但人类作者同样可直接编写 DSL。支持 Linux/macOS/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖单一静态二进制（约 2.3 MB），毫秒级启动
- 纯文本 DSL 编译为 glTF/GLB、PBR 纹理、高度图、WAV、PNG
- 内置视觉与声学 QA：骨骼叠加、运动弧线、频谱图、接缝校验
- 导出适配 Godot 4、Unreal Engine 5、Unity、Three.js、Blender

## 适用场景

- 让 LLM 通过 plaintext DSL 直接产出引擎可用的 3D 与音频资产
- 独立游戏开发者编译低多边形模型、程序化地形与音效
- 在编译器内对照概念图做比例与轮廓 QA

## 场景标签

`代码生成` `图像生成` `语音合成` `图像视频处理` · 领域:编码与开发

## 证据(README 行号)

> L3: > **A headless, single-binary (~2.3 MB) game-asset compiler written in zero-dependency Rust — built for LLMs to auth
> L132: - **LLM-Native Plaintext DSLs (No MCP Required)**: Compact line-oriented syntax with `$var` math expressions, sema

## 星数曲线

```mermaid
xychart-beta
    title "jayzone80/DullahanArtisan 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-09 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7f9f1c8e171f` · [字段定义](../../DATASET.md)*
