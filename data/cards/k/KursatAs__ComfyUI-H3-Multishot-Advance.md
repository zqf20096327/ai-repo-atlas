# KursatAs/ComfyUI-H3-Multishot-Advance

⭐ 11 · Python · NOASSERTION · 推送 2026-08-31 · [GitHub](https://github.com/KursatAs/ComfyUI-H3-Multishot-Advance) · 个人维护

**给 ComfyUI 用户的 MiniMax-H3 多镜头长视频生成节点包**

派生自 MIT 许可的 ComfyUI-H3-Multishot 的 ComfyUI 自定义节点包，不含模型文件。按官方 MiniMax-H3 规格将 4–15 秒的短片段串联为较长序列：用 `---` 分隔独立目标片段、`[Shot N]` 描述片内镜头切换，通过 `shot_cache` 缓存与项目会话节点支持修改后续片段时复用未变更的缓存状态、跨会话续渲。提供统一加载器（按输出连接惰性加载模型/VAE/CLIP、可配置显存预留）、集中渲染控制、T2VA/I2VA/FL2VA/L2VA 任务模式、全参考合同与结构化对白规则，另含实验性的本地 LLM 场景编写节点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 目标片段缓存与命名项目：修改后续片段时复用未变更缓存，可跨 ComfyUI 重启续渲
- 统一 Multi Model Loader：三个模型槽位与各输出按连接惰性加载，含 activation_reserve_gb 显存预留控制
- 支持 T2VA/I2VA/FL2VA/L2VA 任务模式（由实际关键帧张量判定）与全参考合同、结构化对白标签
- 实验性 AI Scenario Director 节点可将用户场景经本地 LLM 转为结构化 Prompt 字段

## 适用场景

- 用 MiniMax-H3 把多段提示词脚本生成连续长视频
- 迭代修改多场景脚本中的某个片段而不重渲全部内容
- 对现有视频换外观/动作或保留原音色重配对白

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Focused MiniMax-H3 multi-shot video nodes for ComfyUI.
> L50: H3 generates 4–15-second clips at 24 FPS. This pack chains those clips into a
> L76: |`MultishotAdvanceSampler` / Multishot Advance Sampler|Main multi-shot sampler with continuity options, prompt spli

## 星数曲线

```mermaid
xychart-beta
    title "KursatAs/ComfyUI-H3-Multishot-Advance 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-15", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-07 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7906763dcef0` · [字段定义](../../DATASET.md)*
