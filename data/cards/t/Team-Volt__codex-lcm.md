# Team-Volt/codex-lcm

⭐ 11 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Team-Volt/codex-lcm) · 组织维护

**为 Codex 提供跨会话本地上下文记忆的 MCP 插件**

以 Codex 原生插件形式安装的本地上下文记忆组件：通过 hooks 记录会话生命周期事件，先写入经过脱敏的追加式 JSONL 日志，再据此构建 SQLite FTS 搜索索引与会话 DAG；以 MCP 工具暴露检索流程（grep 定位、describe 检视、expand 展开证据、pack 打包上下文），并附带 lcm-recall 技能在恢复会话、compaction 后等场景提示模型查询历史。数据全部本地存储，不依赖外部 API、托管服务或嵌入；大字符串截断并记录 SHA-256，令牌类敏感串在入库前脱敏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话事件先落盘 JSONL 再建索引，SQLite 索引可重建且允许失败
- MCP 工具链：lcm_grep/lcm_describe/lcm_expand/lcm_pack_context 等检索流程
- 脱敏存储：tokens/API keys/密码等键与常见令牌串入库前脱敏
- 可导入既有 Codex 会话转录（默认 ~/.codex/sessions），支持 dry-run 与去重

## 适用场景

- 恢复长任务或 compaction 后让 Codex 查回此前工作
- 跨会话检索某次会话的错误、工具输出与结论
- 本地留存并检索 Codex 历史会话而不上传数据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Codex LCM is a local context memory plugin for Codex. It captures Codex session
> L25: - Serves MCP tools for the standard LCM flow: grep for candidates, describe
> L106: codex plugin marketplace add Team-Volt/codex-lcm --ref v0.2.12

## 星数曲线

```mermaid
xychart-beta
    title "Team-Volt/codex-lcm 星数(近 3 点)"
    x-axis ["2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-28 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ca1334ff8a49` · [字段定义](../../DATASET.md)*
