# gusnion/WaifuStudio

⭐ 149 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/gusnion/WaifuStudio) · [官网](https://www.patreon.com/gusnon) · 个人维护

**本地/私有云动漫图像视频音频生成工作室**

面向 Windows/Linux 的开源动漫创作工作室，覆盖角色设计（OC Maker）、图像生成、视频生成、语音/环境音生成、剪辑时间线与 MP4 导出、RealESRGAN 超分与 RIFE 插帧。数据与 SQLite 画廊留在本地；生成引擎 ComfyUI 可运行在本地 GPU（RTX 3060 12GB 参考）或自备云 GPU（GCP L4/RunPod/Vast.ai）。提供 LM Studio 风格模型中心（HuggingFace+ Civitai）与面向 AI agent 的 SKILL.md 手册。VIDEO 标签为 beta；部分推荐模型许可为非商业或仅研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像/视频/音频/编辑/超分/时间线导出的完整创作管线
- 数据与 SQLite 画廊本地留存，无云账号、遥测或远程 API
- ComfyUI 支持本地 GPU 或私有云 GPU（GCP L4/RunPod/Vast.ai）
- 内置 SKILL.md 与 8 篇 agent 指南，可交给 AI agent 配置运行

## 适用场景

- 本地生成和管理动漫风格角色与图像
- 生成短视频并组装导出 MP4
- 在自有云 GPU 上运行生成引擎而数据留在本地

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L13: WaifuStudio is an open-source anime image, OC, audio and video studio for **Windows and Linux**. Your gallery, char
> L17: One web app for the full character pipeline:
> L29: - **Image workflow:** natural-language SDXL models receive the prompt in the general field; tag-based models keep u


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `13be01fa2be1` · [字段定义](../../DATASET.md)*
