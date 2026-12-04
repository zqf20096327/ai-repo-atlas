# ebarti/JobCtrl

⭐ 84 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/ebarti/JobCtrl) · [官网](https://jobctrl.dev) · 个人维护

**本地优先的求职自动化应用：评分、改简历、审批后投递**

本地运行的求职流程工具：搜索职位、基于保存的证据给出 1–10 匹配分、从已批准的措辞组装简历、生成申请包并等待用户审批后投递。数据存于 ~/.jobctrl/，无账号无托管后端；发现与准备流程基于 DBOS 持久化工作流引擎。默认不自动投递，浏览器表单由用户自行填写提交，唯一自动投递的是经批准的 Gmail 邮件；设有每日 LLM 预算（默认 $25）。发布版仅支持 Apple 芯片 Mac（macOS 15+）。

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

- 基于证据的 1–10 匹配评分，事实支持与措辞覆盖分开呈现
- 从已批准措辞生成简历，Plate 编辑器内修改后人工审核
- 审批门控投递：浏览器表单用户自填，自动邮件需事先批准
- DBOS 持久化工作流，中断后保留任务身份；每日 LLM 预算上限

## 适用场景

- 集中跟踪多个职位来源的搜索与申请状态
- 让 AI 基于自己的证据评估岗位匹配度并定制简历
- 希望每份申请都经人工审批后投递

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: JobCtrl finds job postings, explains fit against your saved evidence, composes a
> L41: app. Create your profile, then connect an LLM provider (Codex, Claude, or

## 星数曲线

```mermaid
xychart-beta
    title "ebarti/JobCtrl 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-20", "2026-12-03", "2026-12-04"]
    y-axis "stars" 79 --> 87
    line [83, 80, 83, 84, 86, 85, 84, 84]
```

2026-11-01 83 → 2026-12-04 84（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6d5c94257e5c` · [字段定义](../../DATASET.md)*
