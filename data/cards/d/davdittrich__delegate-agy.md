# davdittrich/delegate-agy

⭐ 22 · Shell · 推送 2026-12-03 · [GitHub](https://github.com/davdittrich/delegate-agy) · 个人维护

**把 Claude Code 会话桥接到 agy/Gemini 与带引用搜索的插件**

Claude Code 插件，通过 shell 包装脚本 agy-bridge 调用 agy（Google Antigravity CLI），为 Claude 会话提供 Gemini 模型与带来源引用的联网搜索。按任务类型（search/review/code/analysis/implement）路由到不同模型档位，运行时从 agy models 列表解析最新模型 id 并按账户档位回退；通过 --add-dir 授权与 --sandbox 限制文件访问，按类型限制可用工具；附带 gemini 命名 shim，使依赖 gemini 二进制的框架在 Google 停服后无需改配置继续工作。需已安装并 OAuth 认证的 agy 及 python3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agy-bridge 按 5 种 --type 路由并带模型回退阶梯
- gemini shim 以 gemini 命名接管调用并转发到 agy
- 按类型限制工具与目录授权（--add-dir + --sandbox）
- 安装脚本写入带版本校验与备份/还原的固定路径启动器

## 适用场景

- 让不同厂商模型独立审查 Claude 生成的代码
- 搜索需要引用来源 URL 的最新信息
- 在 gemini CLI 消费档停服后保持现有框架可用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: A Claude Code plugin that routes tasks to agy (Google Antigravity CLI), giving your Claude sessions access to Gemin
> L26: **`agy-bridge`** is a shell script that wraps `agy` with type routing, reasoning `--effort` selection, `--json-sche

## 星数曲线

```mermaid
xychart-beta
    title "davdittrich/delegate-agy 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-07", "2026-12-12", "2026-12-21"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-22 20 → 2026-12-21 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dd8ed8c70825` · [字段定义](../../DATASET.md)*
