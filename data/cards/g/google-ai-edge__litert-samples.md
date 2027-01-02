# google-ai-edge/litert-samples

⭐ 533 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/google-ai-edge/litert-samples) · [官网](https://developers.google.com/edge/litert) · 组织维护

**给端侧开发者的 LiteRT/LiteRT-LM 官方示例、转换配方与 agent 技能库**

Google AI Edge 团队维护的中心开发者仓库，收录 LiteRT 与 LiteRT-LM 的参考应用（Android/iOS/Flutter/Web/Linux/树莓派）、端到端模型转换与量化配方、真实设备基准测试，以及供 AI 编码代理使用的 SKILL.md 技能集。与 Hugging Face litert-community 组织集成，提供 400+ 预转换模型的浏览、筛选入口与 litert CLI 快速上手路径，按 Level 1-5 渐进组织从浏览器试用到生产部署的流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 Android/iOS/Flutter/Web/桌面/树莓派的参考示例应用
- models/ 下的可复现转换、量化与验证配方（MiniCPM、SAM 3、Zipformer ASR 等）
- 9 个 SKILL.md 编码代理技能，可通过 gh skill install 安装
- LiteRT Model Zoo 单应用覆盖 34 个任务，从 litert-community 流式拉取权重

## 适用场景

- 在手机或浏览器上跑通一个端侧 LLM/视觉/语音模型示例
- 把 Hugging Face/PyTorch 检查点转换并量化为 .litertlm/.tflite
- 用 AI 编码代理按技能手册搭建端侧 AI 应用
- 在云端真机上对模型做基准测试与对比

## 场景标签

`语音识别` `模型量化` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5:  **Official sample applications, end-to-end model conversion recipes, model benchmarks, and AI coding agent skills f
> L80: |**`google-ai-edge/litert-samples`** *(You are here)*|Reference apps (Android, iOS, Flutter, Web, Linux/Pi), conver
> L123: 5. **Level 5 — Agent Skills & Cloud Device Farm**: Automate the entire lifecycle with AI coding agents and benchma

## 星数曲线

```mermaid
xychart-beta
    title "google-ai-edge/litert-samples 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 509 --> 534
    line [511, 512, 513, 514, 516, 517, 518, 519, 522, 524, 526, 528, 529, 530, 531, 532, 532]
```

2026-12-04 511 → 2027-01-02 532（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `669e8a2a321c` · [字段定义](../../DATASET.md)*
