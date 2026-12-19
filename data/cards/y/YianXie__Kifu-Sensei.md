# YianXie/Kifu-Sensei

⭐ 11 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/YianXie/Kifu-Sensei) · [官网](https://kifu-sensei.ai) · 个人维护

**围棋棋谱逐手自然语言解说生成器（KataGo+Claude）**

面向 SDK–DDK 水平围棋爱好者的复盘工具：上传 SGF 后先由自托管的 KataGo HTTP 服务对所有着手做胜率摆动分析，再对关键局面计算所有权图、策略先验与多手变化，Claude 基于这些棋盘数据生成几句话的自然语言解说并写回 SGF。提供 FastAPI 后端、React 前端与一个覆盖 online-go.com 的 Chrome 扩展（未发布，开发中）；用户自带 Claude API key，以 Fernet 加密存储。浏览器扩展端到端流程尚未在真实 Chrome 环境验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KataGo 两遍分析定位关键失误点（默认 20 处，可配置）
- Claude 基于胜率/目差/所有权图等棋盘数据生成解说
- 解说以 C[] 属性写回 SGF，可在 Sabaki 等编辑器查看
- 自带 Claude API key 加密存储，单次复盘 LLM 成本低于 $0.10

## 适用场景

- 上传自己的棋谱获取逐手中文/英文解说复盘
- 在网页棋盘上逐手浏览并跳转到被点评的关键手
- 在 online-go.com 对局页面上叠加解说（扩展 WIP）

## 场景标签

 · 领域:围棋/AI 分析工具

## 证据(README 行号)

> L3: **The first Go game review tool with move-by-move natural-language commentary.**
> L32: 4. Claude receives a structured prompt for each position — ASCII board with the played move and KataGo's top sugges
> L44: - **Configurable reviews** — choose the Claude model, output language, number of comments, token budget, and custom

## 星数曲线

```mermaid
xychart-beta
    title "YianXie/Kifu-Sensei 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-17", "2026-12-19"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-09 10 → 2026-12-19 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b4c86d0cce72` · [字段定义](../../DATASET.md)*
