# google-ai-edge/litert-samples

⭐ 513 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/google-ai-edge/litert-samples) · [官网](https://developers.google.com/edge/litert) · 组织维护

**Google LiteRT 端侧推理的示例应用、模型转换配方与基准测试中心**

google-ai-edge 组织下的开发者示例仓库，覆盖 LiteRT（端侧推理运行时）与 LiteRT-LM（LLM 编排层）的参考应用、模型转换/量化/验证流水线、真机基准测试以及面向 AI 编码代理的 SKILL.md 技能集。样本横跨 Android/iOS/Flutter/Web/Linux/Raspberry Pi，模型从 Hugging Face litert-community 在线拉取，配套 WebGPU 浏览器演示与 Colab 云端真机基准。仓库本身不含核心运行时，需配合 LiteRT-CLI 等生态工具使用。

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

- 34 任务的 Model Zoo 单应用（21 视觉/8 音频/5 文本）
- 端到端模型转换配方（转换/量化/验证/基准）覆盖多个开源模型
- 9 个 SKILL.md 代理技能用于自动化模型生命周期
- 5 个零服务器 WebGPU 浏览器演示与 Chrome 扩展

## 适用场景

- 在手机或树莓派上跑通端侧 LLM/语音/视觉模型
- 把 Hugging Face checkpoint 转换为 .litertlm/.tflite 并量化验证
- 用云真机平台对模型做实机基准测试
- 为编码代理配置端侧模型工作流技能

## 场景标签

`模型评测` `模型量化` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L5:  **Official sample applications, end-to-end model conversion recipes, model benchmarks, and AI coding agent skills f
> L62: |**`google-ai-edge/litert-samples`** *(You are here)*|Reference apps (Android, iOS, Flutter, Web, Linux/Pi), conver
> L22: * **LiteRT** (Google's high-performance, cross-platform, production-proven on-device inference, powering Google and

## 星数曲线

```mermaid
xychart-beta
    title "google-ai-edge/litert-samples 星数(近 18 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 489 --> 515
    line [491, 492, 494, 495, 496, 498, 499, 500, 499, 500, 505, 506, 505, 508, 511, 512, 513, 513]
```

2026-11-10 491 → 2026-12-08 513（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `52157fa419c7` · [字段定义](../../DATASET.md)*
