# MantakaMahir/gotiq-harness

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/MantakaMahir/gotiq-harness) · [官网](https://gotiq.co) · 个人维护

**给安全工程师的 AI agent 安全测试工具链：带门禁与沙盒**

以阶段-门禁-工具的结构封装安全测试流程：从授权范围、系统测绘、假设证明到报告与修复验证共 8 个阶段，每阶段有通过条件，无证据不得出报告。可作为 SKILL.md 或 MCP server 运行在 Claude Code、Codex、Cursor 等宿主中，也自带带 Docker 沙盒的 gotiq scan 自主扫描循环。默认只读测试，主动测试需授权记录；输出 md/JSON/SARIF/CSV/coverage 格式。当前为 Alpha 状态，未发布到 PyPI，需从仓库检出安装，Python 3.11+ 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 8 阶段门禁流程，报告前必须有证据，修复需通过安全属性验证
- MCP server 暴露 30 个工具，门禁与审批检查在服务端执行
- 44 个内置安全技能包，Docker 沙盒默认工作区只读挂载
- 支持 Claude Code/OpenCode/Codex/Cursor/Gemini CLI/Copilot/Windsurf 等宿主

## 适用场景

- 对自己拥有或获授权的目标做范围受限的安全扫描
- 按工程师路线测试自有软件并验证修复
- 按漏洞赏金路线测试赏金目标或实验室环境
- 在任何 MCP 兼容 agent 中复用同一测试案例文件夹

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The open security harness for any AI agent.** One shared case, from scope to a verified fix.
> L11: Gotiq puts the working method of a careful security engineer into stages, gates and tools. It runs inside Claude Co

## 星数曲线

```mermaid
xychart-beta
    title "MantakaMahir/gotiq-harness 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 6 --> 9
    line [7, 8]
```

2026-12-25 7 → 2026-12-26 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `b8a34e8d67c8` · [字段定义](../../DATASET.md)*
