# NITISH-027/briefready

⭐ 7 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/NITISH-027/briefready) · [官网](https://briefready-fbpi.onrender.com) · 个人维护

**把客户原始消息核对成已确认/待澄清/缺失决策清单的工具**

接收未编辑的客户邮件、Slack 消息或截图，按 18 种项目清单（共 303 项决策）逐条检查：语言模型只返回原文片段与标记，确定性 Python 代码据此判定 Confirmed/Unclear/Missing，并拒绝编造或超长引用。输出带客户原话佐证的简报、每个缺口对应的追问，支持复制、打印、URL 片段分享与 mailto 发送；可将客户回复回传合并，状态只升不降。提供在线部署地址与仓库自运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型只返回 verbatim 片段，状态由确定性引擎（api/status_engine.py）判定
- 截图 OCR 录入（PNG/JPEG/WebP，≤4MB）与离线 recorded 模式
- 内置 52 条真实客户简报的一致性审计数据（三次重复运行约 82% 一致率）
- 回复合并机制：状态仅向上移动并保留 history

## 适用场景

- 接单前核对客户消息中哪些需求已确认、哪些待澄清
- 为每个缺失决策生成追问并发给客户
- 把客户回复粘贴回系统合并更新状态

## 场景标签

 · 领域:开发者工具/需求分析

## 证据(README 行号)

> L14: BriefReady takes an unedited client email, Slack message, or screenshot and checks it against one of 18 project che
> L93: 3. **Model contract:** `api/gemini.py` sends one batched call containing the checklist and the client message at `M
> L95: 5. **Deterministic status engine:** `api/status_engine.py` verifies each span is verbatim in the source message (up

## 星数曲线

```mermaid
xychart-beta
    title "NITISH-027/briefready 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 8
    line [5, 7, 7]
```

2026-12-30 5 → 2027-01-01 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `696335bc74ec` · [字段定义](../../DATASET.md)*
