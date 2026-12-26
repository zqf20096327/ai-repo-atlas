# AranNomante/is-bul

⭐ 4 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/AranNomante/is-bul) · 个人维护

**为土耳其求职者匹配 CV 岗位并准备申请材料的 CLI/Agent 工具**

在本地运行的求职工具：抓取土耳其本地与可远程岗位，按用户 CV 打 0-100 分并分组（core/diploma/easy 三条 lane），用户挑选后由 agent 生成通用或定向 CV、求职信、表单答案与面试准备材料（Markdown+PDF）。流程在 Claude Code 内以 /apply 等斜杠命令驱动，也可接入 Codex、Gemini CLI 等 agent 应用或直接调用 API；浏览器扩展一键填表，但每次发送由用户确认。PDF 处理依赖 pdftotext/pandoc/Chromium，Node.js 24+，无 npm 运行时依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抓取岗位并按 CV 打分，core/diploma/easy 三 lane 组织
- 生成定向 CV、求职信、表单答案与面试准备包（MD+PDF）
- 浏览器扩展一键填表，用户逐步确认、自行发送
- 支持 Claude Code 之外的 agent 应用及 OpenAI/Gemini/Anthropic/OpenRouter/Ollama 等 API 后端

## 适用场景

- 在土耳其找本地或远程工作，筛选与 CV 匹配的岗位
- 为单个岗位定制 CV、求职信和申请表答案
- 记录申请进展并起草跟进邮件
- 用本地模型离线跑岗位打分，数据不出本机

## 场景标签

`网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L7: is-bul finds jobs that fit your CV, in Turkey or remote from Turkey, and gets your applications ready. It collects p
> L17: 3. **Prepare.** Most applications go out with your general CV and a sheet of ready answers (both from `/cv`), which

## 星数曲线

```mermaid
xychart-beta
    title "AranNomante/is-bul 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `5daf76533d32` · [字段定义](../../DATASET.md)*
