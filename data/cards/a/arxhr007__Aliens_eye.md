# arxhr007/Aliens_eye

⭐ 5,343 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/arxhr007/Aliens_eye) · [官网](https://arxhr007.github.io/aliens-eye) · 个人维护

**面向 OSINT 调查者的跨 8000+ 平台用户名扫描器**

基于 Python 的命令行 OSINT 工具，输入用户名后异步扫描 8,000+ 社交平台并汇总同名账号。检测环节由 30 维特征上的启发式评分与随包分发的逻辑回归模型加权混合，输出 Found/Maybe/Not Found 与置信度；辅以控制账号对照、浏览器指纹重试、可选 Playwright 渲染等反误报机制。支持跨站画像关联、递归追踪关联账号、多格式报告，并提供 Python API 与 MCP server。开发者需自行核验结果，Found 仅作线索。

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

- ML 模型与 30 项结构信号混合判定，带控制用户名对照校验
- 支持跨站画像关联（头像哈希/bio/链接聚类）与递归追踪关联账号
- 自检命令输出 precision/recall/F1/FPR，支持录制语料复现评估
- 提供 Python API 与 MCP server，可被 LLM agent 调用

## 适用场景

- 排查某个用户名在各社交平台上的占用情况
- 汇总同一人在多个站点的公开画像并做关联
- 定期重扫监控目标用户名变化并推送通知
- 把扫描能力通过 MCP 接入自己的 agent 工作流

## 场景标签

 · 领域:网络安全/OSINT 信息收集

## 证据(README 行号)

> L7:  AI-OSINT Username Scanner
> L44: - **ML + heuristic detection** — a trained model blended with 30 structural signals (HTTP status, DOM shape, keywor
> L122: 2. **ML model** — logistic regression trained on labeled scans of real (and deliberately fake) accounts, shipped w

## 星数曲线

```mermaid
xychart-beta
    title "arxhr007/Aliens_eye 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 4927 --> 5380
    line [4964, 4975, 5047, 5080, 5090, 5094, 5111, 5134, 5146, 5162, 5170, 5175, 5183, 5205, 5225, 5263, 5275, 5276, 5281, 5285, 5293, 5300, 5307, 5315, 5320, 5323, 5343]
```

2026-12-01 4,964 → 2026-12-31 5,343（+379）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b2f16ba8f5a1` · [字段定义](../../DATASET.md)*
