# ebarti/JobCtrl

⭐ 84 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/ebarti/JobCtrl) · [官网](https://jobctrl.dev) · 个人维护

**本地求职自动化应用：审批门控的职位发现与简历定制**

本地优先的求职自动化应用：搜索职位来源、基于保存的证据生成 1–10 匹配度评估、从已批准的措辞组装简历，并在用户审批后才提交申请。数据存于 ~/.jobctrl/，无账户、无托管后端；发现与准备流程运行在 DBOS 持久化工作流引擎上。使用时需在 Settings 中接入用户自己的 LLM provider 账户，设有每日 LLM 预算上限（默认 $25）；浏览器表单仅支持 dry run 检查，需用户自行填写提交；自动提交仅限经批准的 Gmail 邮件。当前签名版本仅支持 Apple 芯片 Mac（macOS 15+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 审批门控：浏览器表单 dry run 后由用户自行提交，仅批准的 Gmail 邮件可自动发送
- 基于保存证据的 1–10 匹配度评分与简历组装（Plate 编辑器）
- DBOS 持久化工作流，中断后保留身份
- 每日 LLM 预算（默认 $25）与本地 API 绑定 127.0.0.1

## 适用场景

- 私下自动发现职位并按匹配度比较
- 基于已批准措辞定制简历并逐字审阅
- 面试准备工作簿与逐轮复盘

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L17: JobCtrl finds job postings, explains fit against your saved evidence, composes a
> L41: app. Create your profile, then connect an LLM provider (Codex, Claude, or
> L63: 3. **Understand fit:** inspect source-bound requirement assessments and the

## 星数曲线

```mermaid
xychart-beta
    title "ebarti/JobCtrl 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-20", "2026-12-03", "2026-12-07"]
    y-axis "stars" 79 --> 87
    line [80, 83, 84, 86, 85, 84, 84]
```

2026-11-07 80 → 2026-12-07 84（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `52f0d5809e62` · [字段定义](../../DATASET.md)*
