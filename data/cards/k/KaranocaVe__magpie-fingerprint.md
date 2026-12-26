# KaranocaVe/magpie-fingerprint

⭐ 20 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/KaranocaVe/magpie-fingerprint) · 个人维护 · 中文 README

**Magpie 插件：检测模型替换的指纹诊断工具**

嵌入 Magpie 的模型指纹诊断插件，由 lm-detector 驱动：对所选模型发送相同的数值挑战，比较响应指纹，在参考库中排列邻近候选模型，用于调查疑似模型替换。复用 Magpie 已配置的模型、认证与网关，内置的 lmfpd-sdk 锚定 0.2.0 版本；支持批量最多 24 个模型、实时样本计数、取消任务、JSON 导出与本地历史。README 明确排名仅是调查证据而非身份证明，且远程参考数据未做版本锁定或哈希认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数值响应指纹比较，定位参考库中邻近模型
- 复用 Magpie 认证与网关配置，支持 Codex CLI/OpenCode/Cline/Roo Code 头预设
- 本地历史保留原始回复与数据版本，可导出 JSON
- 离线测试无需下载依赖，SDK 以 vendor 方式固定版本

## 适用场景

- 怀疑服务商暗中替换了底层模型时收集证据
- 服务变更后重复同一批挑战对比指纹变化
- 跨多个提供商批量采样并检查实际响应路由

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Investigate suspected model substitution directly in Magpie. Compare numeric
> L8: `lmfpd-sdk` detector ranks nearby reference-bank models. Rankings are evidence
> L9: for investigation, not proof of model identity.

## 星数曲线

```mermaid
xychart-beta
    title "KaranocaVe/magpie-fingerprint 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13 --> 21
    line [14, 15, 14, 15, 16, 17, 18, 19, 20, 20]
```

2026-11-27 14 → 2026-12-26 20（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `24e0b1630f33` · [字段定义](../../DATASET.md)*
