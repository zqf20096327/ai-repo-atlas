# ebarti/JobCtrl

⭐ 85 · TypeScript · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/ebarti/JobCtrl) · [官网](https://jobctrl.dev) · 个人维护

**本地优先的求职自动化应用，每次投递需用户审批**

本地运行的求职管理工具：按配置的来源搜索职位、基于保存的证据生成 1–10 匹配评分、从用户批准的措辞组合定制简历，并在审批门槛后准备投递。数据存于本地 ~/.jobctrl/，无账号无托管后端；LLM 由用户自行连接的 provider 账号提供。发现与准备流程基于 Temporal 工作流引擎保持持久身份。自动投递默认关闭；每日 LLM 预算默认 $25；签名版本目前仅支持 Apple-silicon Mac、macOS 15+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 证据绑定的匹配评估与 1–10 评分，事实支持与措辞覆盖分开呈现
- 简历在 Plate 编辑器中编辑，投递前审查精确渲染文档
- Temporal 工作流引擎保证流程可从中断恢复
- 默认关闭自动投递；每日 LLM 预算上限（默认 $25）

## 适用场景

- 私密地在本地追踪职位发现与申请状态
- 基于证据获得职位匹配评分与定制简历
- 保留人工审批的投递流程（human-in-the-loop）

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: JobCtrl finds job postings, explains fit against your saved evidence, composes a
> L41: app. Create your profile, then connect an LLM provider (Codex, Claude, or
> L87: - Auto-apply is off by default. When on, it sends the email applications you

## 星数曲线

```mermaid
xychart-beta
    title "ebarti/JobCtrl 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-20", "2026-11-29"]
    y-axis "stars" 79 --> 87
    line [80, 83, 80, 83, 84, 86, 85, 85]
```

2026-10-27 80 → 2026-11-29 85（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b643ca785508` · [字段定义](../../DATASET.md)*
