# omnichar/ComfyUI-Omnichar

⭐ 147 · Python · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/omnichar/ComfyUI-Omnichar) · [官网](https://www.omnichar.org) · 组织维护

**ComfyUI 自定义节点：把角色打包为 .char 文件实现跨模型一致角色**

ComfyUI 官方 OmniChar 自定义节点，将角色的参考图像、锁定描述、训练好的 LoRA 与语音片段打包为 .char 文件，供 FLUX.2 Klein、Krea 2、MiniMax H3 等模型在多次生成中保持同一角色。提供 Encode/Load/Decode Character、Apply Character LoRA 等 8 个节点，支持按模型架构选择参考集、语音按对话自动发送；配套 omnichar-sdk Python 库供 ComfyUI 之外集成。运行需 ComfyUI 与 Python 3.10+，角色 LoRA 训练在 OmniChar Studio/Cloud 完成。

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

- .char 文件统一承载参考图像、描述、LoRA 与语音
- 8 个节点覆盖角色编码、加载、解码与 LoRA 应用
- 按模型架构（flux2-klein 等）切换参考图集合
- omnichar-sdk 独立 Python 库可在 ComfyUI 外读取 .char

## 适用场景

- 在 ComfyUI 工作流中跨镜头保持同一角色的脸型、服装与体型
- 用参考图生成角色图像与带语音的对口型视频
- 在自己的 GPU 或云上训练角色 LoRA 后于工作流中调用

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: The official ComfyUI custom node for character consistency. Build a character once as a `.char`
> L29: on your own GPU or OmniChar Cloud. The same file then feeds FLUX.2,

## 星数曲线

```mermaid
xychart-beta
    title "omnichar/ComfyUI-Omnichar 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 138 --> 148
    line [139, 140, 141, 142, 144, 145, 146, 147, 147]
```

2026-11-19 139 → 2026-12-18 147（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `87cfbb5a0792` · [字段定义](../../DATASET.md)*
