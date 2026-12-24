# yinxu-xiong/huawei-training-camp-mcp-connector

⭐ 23 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/yinxu-xiong/huawei-training-camp-mcp-connector) · 个人维护 · 中文 README

**把华为运动健康训练数据接入 AI 客户端的 MCP 服务器**

基于华为 Training Camp（HTC）API 构建的本地 MCP 服务器，向支持 MCP 的 AI 客户端（如 Cherry Studio、Claude Desktop）提供 14 个工具，覆盖训练列表与详情、周期聚合与环比、周趋势、睡眠、静息心率、HRV、跑力与成绩预测、个人纪录等查询。认证采用专用浏览器捕获成功请求头，凭证经 Windows DPAPI 或 macOS 钥匙串本地加密存储，环境变量方式作为兼容回退；Linux 无本地加密存储后端。项目以 Python 3.12+ 源码形式分发，需用户持有华为设备与账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个 MCP 工具：训练查询、周期对比、周趋势、睡眠/静息心率/HRV、跑力与 PB
- 凭证本地加密存储（Windows DPAPI / macOS 钥匙串），支持 401 自动恢复
- 服务从本地向华为官方接口取数，不经过第三方服务器
- 统计类工具输出确定性摘要，无 AI 推断

## 适用场景

- 用自然语言让 AI 分析自己的跑步训练量趋势与单次心率曲线
- 查询最近睡眠、静息心率、HRV 等恢复状态指标
- 获取跑力指数与全马/半马等预测成绩

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L22: App 里一屏屏翻。本项目把这些数据变成 **AI 能直接调用的工具**（MCP，
> L23: Model Context Protocol——一个让 AI 安全使用外部数据的标准协议）。
> L41: |3|一个支持 MCP 的 AI 客户端|如 **Cherry Studio**（免费、对中文用户友好）、Claude Desktop 等|

## 星数曲线

```mermaid
xychart-beta
    title "yinxu-xiong/huawei-training-camp-mcp-connector 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-24"]
    y-axis "stars" 14 --> 24
    line [15, 17, 18, 19, 20, 21, 22, 23, 22, 23]
```

2026-11-25 15 → 2026-12-24 23（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `7ab76cc325eb` · [字段定义](../../DATASET.md)*
