# nidhinjs/prompt-master

⭐ 17,358 · MIT · 推送 2026-12-11 · [GitHub](https://github.com/nidhinjs/prompt-master) · 个人维护

**为任意 AI 工具生成精准提示词的 Claude 技能**

以 Claude Skill 形式安装到 claude.ai 或 Claude Code 的提示词生成技能：对每次请求运行结构化流程——识别目标工具、抽取 9 维意图、最多 3 个澄清问题、自动路由到 14 种提示模板之一、执行 token 精简审计后输出单个可复制提示词块。内置 20+ 工具专属画像（LLM、编程 agent、图像/视频/语音 AI 等），未收录工具用 4 问 Universal Fingerprint 处理。声明只采用效果有界的 5 种技术，排除 Tree of Thought 等易幻觉方法。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.1 天,年发版 0,8 位贡献者
- 涨星:近 1 天 **+41**(自 20261016 起算)
- 平台:— · 协议:OLLAMA

## 能力要点

- 结构化流水线：目标工具检测→意图抽取→澄清提问→模板路由→token 审计
- 20+ 工具专属画像，未收录工具走 4 问 Universal Fingerprint
- 14 种提示模板自动选择，输出单个可复制提示词块
- 检测并改写 37 种浪费额度的提示词模式

## 适用场景

- 为 Cursor/Claude Code 等编程 agent 写清重构或开发任务的提示词
- 生成 Midjourney/Stable Diffusion 的图像生成提示词
- 把自己写的差提示词交给它改写，减少反复重试

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L1: A Claude skill that writes the accurate prompts for any AI tool. Zero tokens or credits wasted. Full context and mem
> L71: Prompt Master runs a structured pipeline on every request:
> L120: Prompt Master includes specific profiles for 20+ tools. For anything not on the list, it uses a **Universal Finger

## 星数曲线

```mermaid
xychart-beta
    title "nidhinjs/prompt-master 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 16126 --> 17470
    line [16238, 16272, 16326, 16354, 16384, 16406, 16450, 16482, 16513, 16552, 16577, 16595, 16642, 16706, 16775, 16808, 16832, 16872, 16888, 16922, 16951, 17009, 17039, 17210, 17281, 17322, 17358]
```

2026-11-24 16,238 → 2026-12-23 17,358（+1,120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f98137ae2d53` · [字段定义](../../DATASET.md)*
