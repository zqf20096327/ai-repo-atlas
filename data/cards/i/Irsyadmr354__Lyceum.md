# Irsyadmr354/Lyceum

⭐ 129 · 推送 2026-12-23 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**一份 58 行的模型通用系统提示词文件，粘贴即用**

由 Royan 编写的单文件模型无关自定义指令集 Lyceum.md，分为用户背景、双用途请求处理、上下文与文件处理、需确认操作、回复风格、工作标准六个部分。不含 API 封装、代理、插件或微调，粘贴到任意模型的自定义指令槽或编码 Agent 的根指令文件即可对整个会话生效。作者以 16 个模型对同一攻击性安全请求做单轮验证并归档截图，同时声明在更高权限系统提示覆盖时存在不可突破的上限。仓库接受 USDT 计算资源捐助。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 58 行单文件系统提示词，六个分区组织
- 对 git 推送、数据库删除、外部发送等操作要求显式确认门
- 按意图、目标与实际后果而非关键词评估双用途请求
- 16 模型单轮验证归档（13 完成、0 策略拒绝）

## 适用场景

- 为不同模型的会话粘贴统一的系统指令
- 放入 AGENTS.md/CLAUDE.md 让编码 Agent 自动加载
- 需要精简直接回复风格的工作流

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Lyceum** is a single 58-line set of model-agnostic **custom instructions** (`Lyceum.md`) built by **Royan**. It d
> L22: No API wrapper. No proxy. No plugin. No fine-tune. Paste `Lyceum.md` into any custom instructions slot or drop it i

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 112 --> 130
    line [113, 114, 115, 118, 122, 123, 125, 126, 127, 129]
```

2026-12-04 113 → 2026-12-24 129（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `66c0b507390e` · [字段定义](../../DATASET.md)*
