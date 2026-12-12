# ShawnLi-code/OfferRouter

⭐ 5 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ShawnLi-code/OfferRouter) · [官网](https://shawnli-code.github.io/offerrouter-site/) · 个人维护 · 中文 README

**求职者本地优先的 AI 选岗、企业背调与多平台投递桌面工作台**

面向求职者的桌面应用，将招聘岗位筛选、企业背调与多平台投递管理收束为一个纯 Rust + Tauri 2 原生应用（~6-15MB，无 Node 运行时依赖）。核心机制：内置 9 大职业赛道预设与 5 维简历匹配评分；联网聚合三路公开证据由大模型生成 5 维结构化企业背调卡片；复用本机 ego-browser 持久会话实现低频拟人沟通，遇滑块验证码自动转人工并触发当日熔断。全部数据仅存本地 SQLite，不开启本地 HTTP 端口；无 API Key 时可退回本地规则引擎与模板。Boss 直聘功能完整，智联、51job、牛客等仅同步台账（Beta）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 大职业赛道预设 + 5 维简历匹配评分与分级建议
- 三路公开证据聚合生成 5 维结构化企业背调卡片，7 天本地缓存
- 基于 ego-browser 持久会话的低频拟人沟通与当日自动熔断
- 100% 本地 SQLite 存储，Tauri 2 进程内 IPC，零本地 HTTP 端口

## 适用场景

- 批量筛选 JD 并按模型语义打分过滤外包/培训类岗位
- 投递前聚合公开信息生成企业背调卡片，提示外包与参保异常
- 集中追踪 Boss 等平台的打招呼、HR 回复与面试进展台账
- 用无头 CLI 模式在服务器上做巡检与脚本化投递编排

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **本地优先的 AI 求职选岗、真实企业背调与多平台投递协同桌面应用**
> L69: - **8+ 大模型接口预设**：开箱内置 DeepSeek、硅基流动、智谱 BigModel、通义千问、Moonshot Kimi、OpenAI、Ollama 本地模型与自定义 OpenAI-Compatible 接口；**不填
> L75: OfferRouter 坚持 **Local-First（本地优先）** 架构原则：所有岗位池、企业背调缓存、个人简历、聊天快照与 LLM API Key 均仅保存在你的本地 SQLite 数据库中，前端与 Rust 后端完全通过

## 星数曲线

```mermaid
xychart-beta
    title "ShawnLi-code/OfferRouter 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-09 5 → 2026-12-12 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ea7ad99fd7bc` · [字段定义](../../DATASET.md)*
