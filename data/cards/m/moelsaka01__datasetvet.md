# moelsaka01/datasetvet

⭐ 4 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/moelsaka01/datasetvet) · 个人维护

**训练前核查 Hugging Face 数据集事实的本地 CLI**

本地运行的命令行工具，对 Hugging Face 数据集产出可验证事实报告：检查卡片许可字段有效性、README/许可文件/来源与卡片许可的一致性、死链、split 内精确重复行、train/test 泄漏、空行与 PII 模式匹配；每条事实附固定到 commit 的证据链接，确定性执行，声明不做任何 AI 决策。支持 --json/--md 输出与 --fail-on 退出码，附带 GitHub Action 可在 CI 中随 push/定时运行。需 Python 3.11+，仅用免费端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 许可一致性四态判定（consistent/inconsistent/missing/unknown），不猜测
- 数据健康检查：重复行、泄漏、空行、PII 模式匹配，大数据集自动采样
- 每条事实带 commit 固定证据链接，报告注明扫描器与版本
- 自带 GitHub Action 与 --fail-on 状态触发 CI 失败

## 适用场景

- 训练前核查数据集许可与来源是否一致
- CI 中定期检测数据集死链与 train/test 泄漏
- 筛查数据集中 email/电话等 PII 模式命中

## 场景标签

 · 领域:机器学习/数据质量与治理

## 证据(README 行号)

> L7: A free, local command-line tool that checks a Hugging Face dataset for what its `license:` tag can't tell you:
> L44: - **Card:** licence field present and a valid id, required metadata, citation, stated source.

## 星数曲线

```mermaid
xychart-beta
    title "moelsaka01/datasetvet 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `854d810d6292` · [字段定义](../../DATASET.md)*
