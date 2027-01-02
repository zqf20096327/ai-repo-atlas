# AIverflow/monitok

⭐ 5 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/AIverflow/monitok) · 个人维护

**给 LLM API 开发者的本地 token 用量与成本监控工具**

Monitok 由本地 mitmproxy 代理捕获应用发出的 LLM API 调用，仅记录元数据（时间、模型、token 数、延迟、状态、密钥指纹），不存储 prompt 与响应；随后按采集的费率将 token 折算为成本估算，并以本地网页仪表盘（五个页面）绘制支出、用量、缓存命中、错误、延迟与订阅限额图表。运行于 Linux+systemd，Python 标准库实现，索引存 SQLite。要求 Python 3.12+，安装后需注销重登录使 HTTPS_PROXY 生效。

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

- 本地 mitmproxy 捕获 LLM 调用元数据，不存储 prompt/响应/密钥
- 五页面仪表盘：支出流向、缓存、健康、费率覆盖
- 支持 Claude/Codex 订阅限额窗口与 OpenTelemetry 导出
- Python 标准库实现，SQLite 索引可由日志重建

## 适用场景

- 追踪多个应用与模型的 API 开销变化
- 监控模型延迟与错误率健康状态
- 管理 Claude/Codex 订阅限额的使用窗口
- 审查缓存命中带来的成本节省

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: Monitok shows where your LLM spend goes and how your models behave. A local proxy (mitmproxy) captures the LLM API c
> L9: - **Capture:** a local mitmproxy logs every LLM API call. It keeps per-call metadata only (time, host, path, app, mo
> L43: - Linux with systemd, `sudo` and Python 3.12+. Tested on Ubuntu 24.04.

## 星数曲线

```mermaid
xychart-beta
    title "AIverflow/monitok 星数(近 3 点)"
    x-axis ["2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-21 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `19c462c79113` · [字段定义](../../DATASET.md)*
