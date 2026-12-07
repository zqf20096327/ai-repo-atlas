# omnichar/ComfyUI-Omnichar

⭐ 144 · Python · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/omnichar/ComfyUI-Omnichar) · [官网](https://omnichar.org) · 组织维护

**ComfyUI 节点：跨模型保持角色一致的 .char 角色文件**

ComfyUI 的 .char 格式官方集成插件：把角色的参考图、锁定描述、训练好的 LoRA 与语音片段封装为单个 .char 文件，通过 Encode/Decode Character 等节点在 FLUX.2 dev、klein 9B/4B、MiniMax H3、Krea 2 等模型间复用，保持同一角色的脸、身体、服装与声音一致。支持参考图编号槽位、conditioning 直出、参考 latent 接线、带许可密钥的授权角色。需 ComfyUI 与 Python 3.10+，以 git clone 源码方式安装；另提供独立 omnichar-sdk Python 包。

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

- .char 文件封装参考图、描述、LoRA 与语音，跨模型复用
- 支持批量参考与编号槽位参考、参考图顺序保持
- 语音片段随对话提示词自动发送至 MiniMax H3
- 独立的 omnichar-sdk Python 包，可在 ComfyUI 之外读取 .char

## 适用场景

- 在多个生成模型中保持同一角色的外观一致
- 从脸部/身体/服装参考图构建可移植的角色文件
- 生成带角色固定声音的对话视频
- 在 ComfyUI 中使用 Omnichar Cloud 授权的角色文件

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Official `.char` integration for ComfyUI. Build a character once and keep the same face, body,
> L43: - ComfyUI

## 星数曲线

```mermaid
xychart-beta
    title "omnichar/ComfyUI-Omnichar 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-22", "2026-11-23", "2026-12-06", "2026-12-07"]
    y-axis "stars" 92 --> 148
    line [96, 132, 136, 137, 138, 139, 140, 141, 142, 144, 144]
```

2026-11-07 96 → 2026-12-07 144（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5175c3acced3` · [字段定义](../../DATASET.md)*
