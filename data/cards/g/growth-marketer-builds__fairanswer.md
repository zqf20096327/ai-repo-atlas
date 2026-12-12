# growth-marketer-builds/fairanswer

⭐ 4 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/growth-marketer-builds/fairanswer) · [官网](https://growth-marketer-builds.github.io/fairanswer/) · 个人维护

**品牌方检测 ChatGPT 等助手回答中与自身事实不符的内容并起草修正**

面向营销、SEO 与品牌团队的核查工具：把助手（ChatGPT、Claude、Gemini、Perplexity 等）的回答粘贴进来，逐句对照品牌自己的事实页，标记错误事实、风险表述、缺失风险提示与漏提品牌等问题，并定位自己网站上不一致的那一句话、起草替换文案并在修改前后复测。核心检查是规则驱动、默认在浏览器本地运行，AI 复读为可选（需自备 API key）且不能推翻 must-fix 结论；无事实覆盖的行一律返回 not checked。提供 npm 本地运行与 GitHub Actions 周期巡检。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐句对照品牌自有事实，输出 must fix / should fix / to check 三级标记
- 定位品牌页面上与事实不一致的原句并起草修正、修改前后复测
- 规则优先的确定性检查，未覆盖内容返回 not checked，绝不放行
- 支持 CLI 与 GitHub Actions 工作流定期提问并在必须修复时使运行失败

## 适用场景

- 检查 ChatGPT、Gemini 等对客户说了哪些关于品牌的错误信息
- 金融科技团队核查回答中的 FCA 授权状态、FSCS/FDIC 保障等合规表述
- 每周自动巡检各助手回答并在出现必须修复项时报警

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Find out what ChatGPT gets wrong about you, then fix it on your own site: FairAnswer checks every line of an
> L12: |**The job**|Check an assistant's answer against your own facts, flag what is wrong or risky, find the line on your
> L103: - **Rules first, not a second AI judging the first.** The quick check is free, private, gives the same

## 星数曲线

```mermaid
xychart-beta
    title "growth-marketer-builds/fairanswer 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-09 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `65fabe8a9e4f` · [字段定义](../../DATASET.md)*
