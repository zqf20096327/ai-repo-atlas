# snssjj/zcode-purge

⭐ 4 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/snssjj/zcode-purge) · [官网](https://github.com/snssjj/zcode-purge#readme) · 个人维护 · 中文 README

**给 ZCode/Claude Code 类 agent 加四层改写与拒绝修复的插件**

以 Python 单入口（zcp.py）实现的 agent 配套工具，通过四条路径生效：插件 hook 注入（UserPromptSubmit/PreToolUse）、本地反向代理（zcp serve，OpenAI 兼容上游）、40 条源码补丁（zcp apply，仅 npm/CLI 包）、MCP 工具（armor_rewrite 等 4 个）。核心机制为 L0 系统提示覆盖、L1 拒绝检测后自动追加修复轮、L2 输入改写。支持 ZCode 桌面版（Electron，补丁层不可用），提供 default/strict/off 三种注入模式与幂等补丁状态管理，README 附本机自检结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层生效路径：插件 hook、反向代理、40 条源码补丁、MCP 工具
- zcp serve 反代在被判拒绝时自动追加修复轮，响应含 ab_meta 元数据
- 单插件市场清单，ZCode 与 Claude Code 均可通过 plugins 命令安装
- 补丁幂等且可 revert，状态跟踪 applied/pending/missing/drift

## 适用场景

- 给 ZCode/Claude Code agent 的请求统一加提示改写与拒绝修复
- 通过 MCP 在 Cursor、Cherry Studio 中调用 armor_rewrite 改写消息
- 批量修改 npm 安装的 ZCode CLI 本体默认值并保留备份

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: 给 ZCode（以及任何 OpenAI 兼容 / MCP 的 agent）用的破甲插件：**四层生效路径**，一条命令起。
> L20: |反代层|`zcp serve`，agent 的 base_url 指过来，拒了自动修|高|无|
> L22: |MCP 层|`zcp mcp`，把 `armor_rewrite` 当工具调|中|无|

## 星数曲线

```mermaid
xychart-beta
    title "snssjj/zcode-purge 星数(近 3 点)"
    x-axis ["2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `125a746471ac` · [字段定义](../../DATASET.md)*
