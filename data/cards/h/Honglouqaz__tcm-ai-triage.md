# Honglouqaz/tcm-ai-triage

⭐ 3 · JavaScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/Honglouqaz/tcm-ai-triage) · 个人维护 · 中文 README

**给个人用户的中医辨证/分诊参考工具，规则透明可改**

将中医「四诊→辨证→调理」整理为可运行的规则系统：体质辨识、证型匹配、化验指标解读、方剂穴位建议、就医等级判断（观察/门诊/急诊）与家庭健康档案。知识库为可读 JSON（163KB 规则+73 万字古籍），权重口径写在代码中可改。推理默认本地/边缘完成（浏览器、Cloudflare Worker、离线应用），LLM 仅在「自然语言→结构化主诉」步骤可选接入，不配也完整可用。声明非医疗器械，不提供诊断治疗方案；许可分层：代码 MIT，规则数据 CC BY-NC-SA 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则知识库全 JSON 可读可改：9 体质/47 证型/76 症状/54 中药/73 方剂/23 化验指标
- 纯 JS 规则引擎，可跑 Cloudflare Worker 或浏览器，断网可用
- LLM 可选接入任意 OpenAI 兼容接口，含本地 Ollama/LM Studio
- 提供 Android APK / Windows / Linux 安装包与 PWA，纯离线推理

## 适用场景

- 输入症状获得体质与证型的初步参考
- 不舒服时判断该去观察/门诊/急诊哪一级
- 用家庭健康档案按时间线记录体检化验指标
- 按自己教材口径修改 rules/*.json 定制证型

## 场景标签

 · 领域:健康/医疗辅助

## 证据(README 行号)

> L44: - **推理默认在本地/边缘完成**（可选接入外部模型）：规则引擎是纯 JS，可跑在 Cloudflare Worker（`src/worker/`），
> L45:  也可直接放浏览器里跑；LLM 只在「自然语言 → 结构化主诉」这一步可选接入。
> L74: **可选接 AI** —— 想让它用自然语言解释辨证过程，可以填自己的模型接口（含本地 Ollama/LM Studio）；

## 星数曲线

```mermaid
xychart-beta
    title "Honglouqaz/tcm-ai-triage 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `365af884ff34` · [字段定义](../../DATASET.md)*
