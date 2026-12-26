# arxhr007/Aliens_eye

⭐ 5,315 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/arxhr007/Aliens_eye) · [官网](https://arxhr007.github.io/aliens-eye) · 个人维护

**给调查者的 AI 用户名侦查引擎：扫描 7,600+ 平台定位社交账号**

命令行 OSINT 工具，输入用户名后在 7,600+ 平台上异步探测账号是否存在。检测采用 30 维页面特征向量，由启发式打分与随包发布的 logistic regression 模型加权融合（0.9 ML + 0.1 heuristic），输出 Found/Maybe/Not Found 及置信度；命中再经控制用户名对照、错误码降级、浏览器级重试等校验。支持画像信息提取、跨站关联聚类、监视模式与断点续扫，报告可输出 JSON/CSV/HTML/PDF 等格式。README 提示结果仅是待核实线索，模型基于 1,455 个样本训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ML 与 30 项启发式信号融合判定，带置信度输出
- 跨站画像关联聚类（头像哈希、bio、共享链接）
- MCP server 模式允许 LLM agent 调起扫描
- 提供 Python API（aliens_eye.api）供二次开发

## 适用场景

- 排查某用户名在数百个平台上是否被注册
- 为调查收集同一人名下的跨平台账号画像
- 定期监视目标用户名在新平台的出现

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10:  Scan 7,600+ platforms with ML-blended detection
> L44: - **ML + heuristic detection** — a trained model blended with 30 structural signals (HTTP status, DOM shape, keywor
> L121: 2. **ML model** — logistic regression trained on labeled scans of real (and deliberately fake) accounts, shipped w

## 星数曲线

```mermaid
xychart-beta
    title "arxhr007/Aliens_eye 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4859 --> 5356
    line [4900, 4926, 4931, 4964, 4975, 5047, 5080, 5090, 5094, 5111, 5134, 5146, 5162, 5170, 5175, 5183, 5205, 5225, 5263, 5275, 5276, 5281, 5285, 5293, 5300, 5307, 5315]
```

2026-11-27 4,900 → 2026-12-26 5,315（+415）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b80cc444696a` · [字段定义](../../DATASET.md)*
