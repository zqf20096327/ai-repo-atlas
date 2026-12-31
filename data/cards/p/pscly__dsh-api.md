# pscly/dsh-api

⭐ 14 · JavaScript · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/pscly/dsh-api) · [官网](https://www.npmjs.com/package/dsh-apis) · 个人维护 · 中文 README

**DSH 插件：接入 New API 中转站管理模型、价格与用量**

DeepSeek Harness（DSH）的插件，包名 dsh-apis，通过 dsh plugin 命令安装到指定 profile。用户以 New API 站点账号登录（可选作者运营的 SVP AI 或自建站），在面板中选模型、查看分组价格、核对额度、查看最近用量明细并按需充值；登录后复用或创建名为 dsh 的令牌。同步目录与诊断不发送模型推理请求，计费由所选站点规则决定。要求 Node >=22 与特定版本区间的 DSH 宿主，站点需支持访问令牌与刷新 Cookie 的 New API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 New API 站点账号登录 DSH 并在对话中选择模型
- 查看分组价格、额度与最近 30 条用量明细，支持本机核对单次运行的模型请求
- 支持自建站：面板设置或写入 profile 的 cordas.patch.yml（apiBase）
- 内置离线版本检查脚本，只读本机安装清单不联网

## 适用场景

- 在 DSH 中切换多个 New API 中转站的模型与账号
- 核对一次提问在站点侧产生的多笔用量记录
- 自建 New API 站点接入 DSH 对话环境

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # AI 网关 · dsh-apis
> L5: 在 DeepSeek Harness 里用 **New API** 站点账号登录、选模型、看价格和用量。可选作者运营的 SVP AI，也可接自己的站。登录后会复用或创建名为 `dsh` 的令牌。
> L89: - 插件要求 Node `>=22`、DSH `>=0.2.2-rc.1 <0.3.0`。同时满足所装 DSH 自身的 Node 要求。已在 0.2.2-rc.1、0.2.2-rc.5、0.2.3-alpha.4、0.3.0-rc

## 星数曲线

```mermaid
xychart-beta
    title "pscly/dsh-api 星数(近 11 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 5 --> 18
    line [6, 11, 12, 13, 16, 17, 15, 16, 15, 14, 14]
```

2026-12-13 6 → 2026-12-31 14（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `03fed21782b3` · [字段定义](../../DATASET.md)*
