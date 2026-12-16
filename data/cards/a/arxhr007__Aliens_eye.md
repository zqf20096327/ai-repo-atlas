# arxhr007/Aliens_eye

⭐ 5,205 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/arxhr007/Aliens_eye) · [官网](https://arxhr007.github.io/aliens-eye) · 个人维护

**给 OSINT 研究者的 AI 用户名跨平台扫描引擎（7,700+ 站点）**

命令行 OSINT 工具：输入用户名后在 7,700+ 平台异步探测账号是否存在。检测机制为启发式引擎与内置逻辑回归模型双裁判投票（30 维 HTML 特征），输出 Found/Maybe/Not Found 及置信度；结果需经 404 校验、机器人页降级与随机对照用户名三重核查。提供资料提取、跨站关联、递归扩展、watch 模式、可续传扫描与多格式报告；支持代理/Tor、MCP server 暴露给 LLM agent、以及 Python API 与模型重训练。README 明确结果仅为待核实线索，仅限教育与合法 OSINT 用途。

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

- ML+启发式双裁判检测，30 维 HTML 特征向量投票
- 随机对照用户名复检与三级核查降低误报
- 跨站关联聚类、递归扩展与 watch 模式
- MCP server 模式与 Python API（aliens_eye.api）

## 适用场景

- 调查某用户名在各社交平台的注册分布
- 定期 watch 监控用户名出现/变化并告警
- 通过 Python API 把扫描能力集成进自己的 OSINT 工具
- 将扫描作为 MCP 工具暴露给 LLM agent 调用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L42: - **ML + heuristic detection** — a trained model blended with 30 structural signals (HTTP status, DOM shape, keywor
> L117: 2. **ML model** — logistic regression trained on labeled scans of real (and deliberately fake) accounts, shipped w

## 星数曲线

```mermaid
xychart-beta
    title "arxhr007/Aliens_eye 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 4796 --> 5242
    line [4833, 4836, 4842, 4847, 4852, 4854, 4857, 4864, 4872, 4900, 4926, 4931, 4964, 4975, 5047, 5080, 5090, 5094, 5111, 5134, 5146, 5162, 5170, 5175, 5183, 5205]
```

2026-11-17 4,833 → 2026-12-16 5,205（+372）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8d7f136303c4` · [字段定义](../../DATASET.md)*
