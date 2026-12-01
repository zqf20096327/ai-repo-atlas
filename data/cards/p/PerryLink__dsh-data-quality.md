# PerryLink/dsh-data-quality

⭐ 56 · TypeScript · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/PerryLink/dsh-data-quality) · [官网](https://www.npmjs.com/package/dsh-data-quality) · 个人维护 · 中文 README

**给 DeepSeek Harness agent 的确定性 CSV 数据梳理/清洗/核查插件**

面向 DeepSeek Harness 的社区插件，把 CSV/TSV/JSON/JSONL 读入后在 harness 进程内用零依赖 TypeScript 做确定性计算：data_profile 输出行列统计、类型推断、重复检测与 DAMA 六维计分卡；data_clean 按声明式规则去重/填充/类型转换/单位归一且不覆盖源文件；data_verify 提供七类核查规则并附失败行证据；data_report 可按 reportKey 读回持久化报告并渲染离线 HTML。无网络、无凭据、无模型调用，模型只负责选工具与解读结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四工具表面：data_profile / data_clean / data_verify / data_report
- 确定性 reportKey 机制，模型可见数字均可回查，verifyCitations 契约核验引用
- 声明式清洗与核查规则（dedupe/fill-missing/coerce-type 等；not-null/unique/range/regex 等）
- 硬保险丝：maxRows 200000、maxFileSizeMB 64，超限响亮拒绝，支持确定性采样

## 适用场景

- 让 agent 分析工作区 CSV 时拿到可复算的画像报告而不是模型心算
- 对持仓/业务表格执行去重、单位归一等声明式清洗并留审计日志
- 用 not-null/unique/range 等规则核查数据集并保留失败行证据
- 把梳理结果渲染成自包含离线 HTML 报告交付

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的确定性数据质量插件：行列数、缺失率、重复行、类型推断、六维计分卡与七类核查规则全部在 harness 进程内用纯 TypeScript 计算，报告落进、`data_quality` 存储域。
> L40: 给模型一份 CSV，`dsh-data-quality` 先把它读成结构化数据集，再用纯函数算出你应该知道的一切：多少行多少列、哪些列是混合类型、缺了多少、重复了多少、数值分布和离群点长什么样，最后给出一张 DAMA 六维计分卡。
> L91: - **`ctx.dataQuality` 服务** —— 其他插件可选消费的 Cordis 服务（`inject = ['dataQuality']`）。除支撑工具的三个数据集操作外，还实现冻结的 `verifyCitation

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-data-quality 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-19", "2026-11-22", "2026-11-25", "2026-12-01"]
    y-axis "stars" 52 --> 57
    line [54, 53, 54, 55, 56, 56]
```

2026-10-29 54 → 2026-12-01 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5ac5dd2528e6` · [字段定义](../../DATASET.md)*
