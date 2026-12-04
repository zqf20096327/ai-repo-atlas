# anthonyhann/token-pilot

⭐ 4 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/anthonyhann/token-pilot) · [官网](https://anthonyhann.github.io/token-pilot/) · 个人维护 · 中文 README

**AI 工具本地用量与费用的聚合账单工具**

读取 Claude Code、Codex、Kimi Code 等 AI 编码工具在本机写入的用量日志，合并为按宿主/按模型双维度的月账单，输出月底预测、预算告警与超额调用检测；另提供订阅额度与余额查询、缓存节省统计与压缩潜力估算。形态包括 CLI、本地看板和 macOS/Windows 状态栏应用，全程不上传数据、不代理请求。不写本地用量日志的工具（如 Copilot、Cursor 等 12 款）只能检测安装、读不到 token。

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

- 多宿主日志合并账单：按宿主/按模型双维度 + 月底预测
- 国产模型（DeepSeek/GLM/Kimi/Qwen 等 9 家）经宿主日志 model 字段自动归一
- 预算进度、超支系统通知与单会话 ≥30 次调用的打转检测
- 订阅额度与余额查询，覆盖 OpenCode Go/火山方舟/GLM/DeepSeek/Kimi/OpenRouter

## 适用场景

- 同时使用多个 AI 编码工具时查看合并的月度费用
- 设月度预算并在超支时收到通知
- 排查 Agent 死循环调用和上下文过长造成的浪费
- 查询各家平台订阅额度与账户余额

## 场景标签

 · 领域:AI 工具生态/用量与成本监控

## 证据(README 行号)

> L7: 同时用 Claude Code / Codex / Kimi Code 跑国产模型的人，终于能答上「这个月给 AI 烧了多少钱」——只读本地日志，数据不出本机。
> L15: > 它**不是**云服务，也不是代理：不注册、不上传、不改你的请求——只在你本机读日志算账。账单算不准，一切免谈，所以对账脚本逐项一致是本项目第一优先级。
> L90: **兼容你的工具链：** Claude Code ✅ · Codex ✅ · Kimi Code ✅ · OpenCode ✅（全量 token）· DeepSeek/GLM/Kimi/Qwen/MiniMax/混元/MiMo/L

## 星数曲线

```mermaid
xychart-beta
    title "anthonyhann/token-pilot 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-02 4 → 2026-12-04 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1cc1a5fe175e` · [字段定义](../../DATASET.md)*
