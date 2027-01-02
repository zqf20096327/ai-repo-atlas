# bottradingnet/tradingview-mcp

⭐ 14 · JavaScript · NOASSERTION · 推送 2026-08-23 · [GitHub](https://github.com/bottradingnet/tradingview-mcp) · 组织维护

**通过 MCP 让 Claude 操控 TradingView 桌面图表的 84 工具服务器**

一个 MCP 服务器，经 Chrome DevTools Protocol 连接本机运行的 TradingView Desktop，向 Claude 暴露 84 个工具，覆盖图表读取与导航、Pine Script 编写/注入/编译/调试、画线标注、警报管理、回放练习、截图、多窗格布局与 JSONL 流式监控；每个工具同时提供 `tv` CLI 命令并以 JSON 输出便于管道处理。需有效 TradingView 订阅与已装桌面应用，不执行真实交易，数据全程留在本机，仅有少量请求走 TradingView 自身端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 84 个 MCP 工具，每个同时对应一个可管道化的 `tv` CLI 命令
- 通过 CDP 读取与控制本机 TradingView Desktop，不修改文件、不拦截流量
- Pine Script 全流程：写入、注入、编译、读取错误并迭代
- JSONL 流式轮询本地实例用于行情/指标监控

## 适用场景

- 让 AI 助手代为读取指标值、切换品种与周期并给出图表分析
- 用自然语言驱动 Pine Script 的编写、编译与调试
- 为本地监控脚本流式采集图表价格与指标数据
- 研究 LLM agent 与专业交易界面交互的课题

## 场景标签

`AI 助手` `金融量化` · 领域:对话与助手

## 证据(README 行号)

> L5: Connect Claude to your TradingView Desktop charts. This MCP gives your AI assistant eyes and hands on your own chart
> L68: This is not a trading bot. It is an interface layer that makes a trading application legible to an LLM agent, allow

## 星数曲线

```mermaid
xychart-beta
    title "bottradingnet/tradingview-mcp 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-27 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `70e11835ff40` · [字段定义](../../DATASET.md)*
