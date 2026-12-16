# v-yun/FirstSequence

⭐ 4 · Shell · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/v-yun/FirstSequence) · 个人维护 · 中文 README

**自托管、假设驱动的自主渗透测试平台**

自托管的自主渗透测试平台：输入目标资产、业务画像与授权范围后，由规划者、执行者、验证者、旁路审计、报告员组成的 AI agent 团队建立目标模型、生成可证伪假设、派发测试路线，并以可复现证据证实危害、产出报告（可导出 docx）。默认开启护栏：范围外主机在命令发出前拦截、对目标的 DELETE 请求进人工审批、模型不能自行扩大授权。仅以 Docker 镜像发布，源码未公开，UI 支持中英文切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 假设驱动而非清单驱动的自主渗透测试流程（可回退为目标分解）
- 独立验证者模型复核每项验收标准，未证实不算发现
- 默认护栏：范围外命令拦截、DELETE 审批、旁路审计
- 结论可追溯到路线、工具输出与请求/响应记录

## 适用场景

- 对已授权目标开展自主渗透测试并留存证据链
- 按业务画像生成假设驱动的测试路线
- 需要人工审批高危操作的红队场景

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L16: Give it a target and a business profile — what the business is, where the money and the data live, what you are aut
> L22: - **Hypothesis-driven, not checklist-driven.** The planner first models the business (flows, trust boundaries, role
> L98: Proprietary, image only: you may download, install and run the released image; you may not redistribute, modify or 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4138de6037df` · [字段定义](../../DATASET.md)*
