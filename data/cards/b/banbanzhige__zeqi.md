# banbanzhige/zeqi

⭐ 248 · Java · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/banbanzhige/zeqi) · 个人维护 · 中文 README

**面向求职者的本地招聘信息聚合与 AI 求职决策工作台**

Tauri + Spring Boot 构建的 Windows 桌面应用：只读采集聚合 Boss 直聘、智联、猎聘、51job 四平台在招岗位，本地计算薪资分位、技能热榜与 10 维评分筛岗，后台蹲岗并通过 8 个通道推送；接入 DeepSeek、通义千问、Kimi、Ollama 等模型执行联网背调、零编造简历改写与面试备战。日常打分与蹲岗不消耗模型 Token，仅深度分析按需调用，外发前本地脱敏。许可为 PolyForm Noncommercial，禁止商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 4 平台岗位聚合、去重、薪资分位（P25/中位/P75）与商圈地图
- 本地 0 Token 的 10 维评分与红线一票否决筛岗，5 套策略预设
- AI 联网背调、零编造简历优化、STAR 面试腹稿与多 Offer 时薪对比
- 托盘蹲岗 + 邮箱/Bark/企微/飞书/钉钉等 8 通道推送，3 档防风控护栏

## 适用场景

- 求职前摸清同城真实薪资与技能需求行情
- 后台蹲守好岗并即时推送到手机
- 用 AI 做公司背调、改简历和面试准备
- 多 Offer 之间折算时薪做量化对比决策

## 场景标签

 · 领域:求职招聘/个人效率工具

## 证据(README 行号)

> L63: 纯聊天 AI 像一位聪明但两手空空的顾问——你得自己跑腿找岗位、复制粘贴、记笔记，聊完关掉窗口它就忘了。择栖做的不是“再套一个聊天框”，而是**给 AI 配齐真实数据、工具、标尺与长期记忆的本地工作台（AI Harness）**：
> L137: 不用学写 Prompt、不用来回复制粘贴 JD。接上 **DeepSeek、通义千问、智谱 GLM、Kimi / Moonshot、OpenAI 或本地 Ollama**，全套专业顾问流程点一下就能跑通：
> L165: 1. 前往 Releases 发布页 下载 Windows 全内置便携包 **`ZeQi-Portable-Full-*.zip`**（内置 Java、Node.js 与开源 Chromium）。桌面窗口依赖 Windows 1

## 星数曲线

```mermaid
xychart-beta
    title "banbanzhige/zeqi 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 14 --> 262
    line [34, 231, 242]
```

2026-12-09 34 → 2026-12-12 242（+208）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `647a5860b0a5` · [字段定义](../../DATASET.md)*
