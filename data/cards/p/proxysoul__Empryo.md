# proxysoul/Empryo

⭐ 1,696 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/proxysoul/Empryo) · [官网](https://empryo.com/) · 组织维护

**给开发者的 AI 编码代理：基于仓库地图与 AST/LSP 编辑代码**

一个 AI coding harness，覆盖桌面、终端与无头 CI 三种形态：先构建仓库的代码地图并自动安装所需语言服务器，再按函数/类符号精确替换编辑代码，同一回合内运行类型检查、lint 与测试并自我修复。按项目记录决策与历史 bug。支持接入任意模型或已有订阅的 plan。安装走 curl/irm 脚本，桌面安装包仅从官网下载。注意：本仓库仅含 SoulForge 许可下的 v2 核心与引擎代码，v3 起的完整产品为闭源专有软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 先读代码地图再编辑：按函数/类符号精确替换
- 同一回合内自动运行 typecheck/lint/测试并修复
- 后台自动安装语言服务器并检测测试/lint/类型检查命令
- 同一 agent 与记忆在桌面、终端、无头 CI 通用

## 适用场景

- 让 AI 代理在本地仓库执行带验证的代码修改
- 在 CI 中无头运行编码代理完成自动化改动
- 希望代理理解跨文件引用关系后再动手编辑

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L29: Then connect a model and prompt. Code intelligence works out of the box: Empryo maps your code, installs the langua
> L56: This repository contains the public SoulForge v2 core and engine code under its existing SoulForge license. It is n

## 星数曲线

```mermaid
xychart-beta
    title "proxysoul/Empryo 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1626 --> 1702
    line [1632, 1634, 1640, 1644, 1645, 1646, 1650, 1652, 1658, 1659, 1662, 1663, 1665, 1669, 1675, 1676, 1681, 1683, 1686, 1690, 1691, 1694, 1696]
```

2026-11-24 1,632 → 2026-12-23 1,696（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `42ff5c4094cb` · [字段定义](../../DATASET.md)*
