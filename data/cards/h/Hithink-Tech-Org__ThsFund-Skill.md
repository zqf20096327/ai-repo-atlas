# Hithink-Tech-Org/ThsFund-Skill

⭐ 60 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Hithink-Tech-Org/ThsFund-Skill) · 组织维护 · 中文 README

**给 AI 工具接入同花顺爱基金查持仓与交易**

同花顺爱基金官方交易 Skill，仓库自带 Python SDK（aijijin-sdk）。装入支持 Skills 的 AI 客户端后，可通过自然语言完成持仓查询、盈亏查看、基金申购/赎回、交易记录查询与撤单；v0.3.0 支持快捷交易与自动下单，默认每笔需用户确认。需 Python 3.7+ 与 pip，安装方式为克隆仓库并安装自带 .whl 包，首次使用须经同花顺 App 授权。声明仅上报基础意图类型，不含基金代码、金额等明细。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过对话完成查持仓、买卖基金、查记录、撤单等基金交易操作
- 快捷交易模式支持设定付款方式、单笔上限与有效期，可接入定时任务自动下单
- 仓库自带 aijijin-sdk 的 .whl 安装包，提供 macOS/Linux/Windows 安装流程
- 可搭配 Financial-API（hithink-finance）获取行情、净值、财务数据

## 适用场景

- 在 AI 客户端里直接查询爱基金总资产、持仓与当日盈亏
- 用一句话让 AI 代为申购、赎回或撤单
- 配置快捷交易规则后接定时任务到点自动定投

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L15: `thsfund` 是同花顺爱基金官方交易 Skill（仓库自带 Python SDK）。装进支持 Skills 的 AI 工具后，查持仓、买卖基金、撤单都能直接打字搞定，不用来回切 App。
> L3:  别只让 AI 帮你分析基金了，现在可以直接让它查持仓、下单、跑定投。

## 星数曲线

```mermaid
xychart-beta
    title "Hithink-Tech-Org/ThsFund-Skill 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15"]
    y-axis "stars" 5 --> 65
    line [10, 33, 53, 60]
```

2026-12-09 10 → 2026-12-15 60（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9251ae229b9c` · [字段定义](../../DATASET.md)*
