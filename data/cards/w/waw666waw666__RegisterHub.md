# waw666waw666/RegisterHub

⭐ 423 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/waw666waw666/RegisterHub) · [官网](https://waw666waw666.github.io/registerhub-demo/) · 个人维护 · 中文 README

**账号注册自动化框架：AI Agent 自动编写并运行站点注册适配器**

基于 Python 标准库与 Playwright 的账号注册自动化框架，提供零依赖 Web 工作台、CLI 与离线靶场。内置流式 AI Agent，支持 OpenAI/Anthropic 兼容协议，通过 16 项工具（URL 探测、HAR 分析、适配器写入、试跑验活等）自动为新站点编写并验收注册适配器；并内置加密邮箱池（Outlook/iCloud/IMAP）、代理池、OpenCV 滑块求解与 CDP 桥接。主仓库不含商业站点硬编码，另有 5 个独立派生实战仓库；多并发批跑等能力属 Pro 商业版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置流式 AI Agent：探测目标站、自动写适配器、试跑与验活闭环
- 内置加密邮箱池与代理池（Outlook OAuth2/iCloud/IMAP + 静态/住宅/API 提取源）
- OpenCV 滑块求解、CDP 桥接 AdsPower/BitBrowser/本地 Chrome
- Token 消耗看板与小时账本，支持 CSV/JSON 导出

## 适用场景

- 在授权环境下测试注册表单自动化流程
- 让 AI Agent 为新站点生成注册适配器并本地验收
- 统一管理注册用的邮箱池与代理池
- 通过 Web 工作台查看 LLM Token 消耗与调用日志

## 场景标签

`浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3:  零依赖可视化 Web 工作台 · 全自主流式 AI Agent · 工业级账号自动化注册框架
> L36: - **真能自主跑通新站的内置流式 AI Agent**：
> L138: 主仓库保持 **100% 纯净（零商业站点硬编码）**，开箱自带 `demo`（离线 Base64 靶场）、`automation_exercise`（公开多步测试靶场）和 `_template` 标准模板。

## 星数曲线

```mermaid
xychart-beta
    title "waw666waw666/RegisterHub 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 387 --> 426
    line [390, 400, 411, 417, 423, 423]
```

2026-11-26 390 → 2026-12-01 423（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d2f80d25c1d0` · [字段定义](../../DATASET.md)*
