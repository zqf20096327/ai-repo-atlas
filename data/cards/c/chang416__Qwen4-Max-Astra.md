# chang416/Qwen4-Max-Astra

⭐ 155 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/chang416/Qwen4-Max-Astra) · 个人维护 · 中文 README

**面向繁中用户、在 8 GB 显卡本地运行的无审查 Qwen4-35B 微调与推理调校工具链**

本仓库不存放模型权重，而是提供一套可复现工具链：下载三颗固定版本的 LoRA（写码、数理、抗假 URL），纯 CPU 执行 FP32 正交合并与再量化，组装限槽混血专家包与 MTPv2 词表，产出可在 Basalt v0.8.0 引擎或 GGUF 格式加载的模型包。提供繁中（Formosa）与英文两个版本，配套零依赖 agent（Cognition 3.5，含 Critic 红队模式与工具调用信心闸门）。限制：Basalt 路径要求 Blackwell sm_120/sm_121 显卡，其他显卡走 GGUF 且速度数字不适用、品质未实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 CPU 约 10 分钟一键复现 LoRA 正交合并与量化打包流程
- 针对 8 GB 显存的 Basalt 引擎调校：零 SSD 分页、192K 实战上下文
- 非 Blackwell 显卡提供 GGUF 备选路径（llama.cpp/LM Studio 加载）
- 附零依赖 Cognition 3.5 agent，含红队反驳模式与工具调用低信心拦截

## 适用场景

- 在 8 GB 消费级显卡上本地运行繁体中文模型
- 复现并验证该模型包的完整构建流程
- 用本地 agent 执行写码、财报研究等任务

## 场景标签

`微调` `模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L25: **Qwen4-Max-Astra v2.0（Formosa Edition ＋ Global English Edition）** 從 **權重層（FP32 TSV-M 三強正交融合＋DAQ 再量化＋限槽混血 `STQ-2.85
> L82: 本倉庫不存放 25.9 GiB 二進位模型檔，提供 **100% 公開可重現工具鏈**，一般家用電腦純 CPU 即可完成打包（若要重現 **全球英文版**，請見 `en/README.md`）：
> L86: - 推論引擎：Basalt v0.8.0+（需 `src/tools` 目錄；**主顯卡必須是 Blackwell sm_120／sm_121**，其他顯卡請走 GGUF 流程）

## 星数曲线

```mermaid
xychart-beta
    title "chang416/Qwen4-Max-Astra 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 167
    line [22, 92, 143, 146, 147, 149, 150, 151, 152, 153, 154, 154]
```

2026-12-16 22 → 2027-01-02 154（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `6114de3809eb` · [字段定义](../../DATASET.md)*
