# BaronCyrus/dsh-packycode-api

⭐ 31 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/BaronCyrus/dsh-packycode-api) · 个人维护 · 中文 README

**让 DSH 用户用 PackyCode Key 做模型路由、Key 轮换与余额显示**

面向 DeepSeek Harness（DSH）的插件：安装后自带 PackyCode 模型分组，无需配置 provider；按添加顺序轮换多个 API Key，额度用尽或被拒绝时切换下一个；设置页展示每个 Key 的分组、可用模型与余额。特定分组下会话由本机 Claude Code、Codex、Antigravity 等 CLI 执行，其余走插件内 HTTP；另提供网页搜索接管、图片生成与自动审查换模型。凭据仅存于本机 DSH 凭据文件。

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

- 多 Key 按顺序轮换，额度用尽或被拒绝时自动切换
- 按 Key 分组选择通道：cc 组走本机 Claude Code CLI，其余走插件内 HTTP
- 设置页展示每个 Key 的剩余/已用/额度/重置周期，输入框显示预计余额
- 网页搜索可改走 PackyCode，后端在 DeepSeek 与 GPT 间切换

## 适用场景

- 在 DSH 中同时管理多个 PackyCode Key 并自动轮换
- 查看每个 Key 的余额与分组可用模型
- 让网页搜索请求经由 PackyCode 计费执行
- 通过不同分组选择 Claude/GPT/DeepSeek 模型通道

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **用 PackyCode 的 API Key，在 DSH 里选模型、轮换 Key、看余额。**
> L9: 安装后自带 `PackyCode` 模型分组，不用改 YAML，也不用另配 provider。
> L23: |**自带模型路由**|安装后模型选择器出现 `PackyCode` 分组，不需要配置 provider，也不用改 `cordis.patch.yml`|

## 星数曲线

```mermaid
xychart-beta
    title "BaronCyrus/dsh-packycode-api 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 24 --> 32
    line [25, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-24 25 → 2026-12-23 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `78028c0795eb` · [字段定义](../../DATASET.md)*
