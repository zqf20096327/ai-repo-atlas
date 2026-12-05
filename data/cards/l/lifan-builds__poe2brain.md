# lifan-builds/poe2brain

⭐ 213 · Python · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**给 PoE2 玩家与 AI 助手提供 0.5.5 版本精确数据的 CLI/MCP 工具集**

面向 Path of Exile 2 0.5.5 版本的领域数据与计算引擎，通过 48 个 MCP 工具和 JSON CLI 两条途径输出：无头 LuaJIT 运行 PathOfBuilding-PoE2 做 DPS/EHP 审计与配装换装、离线 SQLite+FTS5 版本知识库（769 条官方词条、54 条反幻觉规则、中英双语别名）、Trade2 实时比价与升级搜索、精确制作概率求解，以及带 7 类崩溃陷阱校验的掉落过滤器编译器。不要求 POESESSID，采用 GGG OAuth 2.1 PKCE 本地同步；Windows 零编译，Python 3.12+ 与 uv 运行，另有 Web playground。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个 MCP 工具 + 1:1 JSON CLI，供 Claude Code/Cursor 等客户端调用
- 无头 LuaJIT PoB2 守护进程：dewatering 审计、瓶颈诊断、what-if 沙盒
- 离线 0.5.5 SQLite+FTS5 知识库与 54 条反幻觉规则，EN/zh-CN/zh-TW 双语
- 自校验 .filter 编译器（7-trap 校验）、NeverSink 重样式与中英语音提示

## 适用场景

- 让 AI 助手回答 PoE2 机制/配装问题时引用 0.5.5 准确数据
- 按 sleeper 预设筛选被低估的高 DPS 高机动构筑
- 计算制作概率与成本，扫描制作利润
- 生成并校验不会崩溃客户端的掉落过滤器

## 场景标签

 · 领域:游戏/数据工具

## 证据(README 行号)

> L11:  Give Claude Code, Cursor, Antigravity, Codex, or Cherry Studio
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **48 MCP tools** (`poe2brain-mc
> L97:     A["AI Agents & Players<br/>Claude Code · Cursor · Antigravity · Codex · Devin · Terminal"]

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 32 --> 229
    line [48, 91, 121, 151, 173, 192, 213]
```

2026-11-28 48 → 2026-12-05 213（+165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `c0399d6910a1` · [字段定义](../../DATASET.md)*
