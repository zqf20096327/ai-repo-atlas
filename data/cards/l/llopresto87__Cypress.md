# llopresto87/Cypress

⭐ 154 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/llopresto87/Cypress) · 个人维护

**给 AI 编码工具植入角色分工与项目记忆的 Markdown 种子文件**

一组复制进任意代码仓库的 Markdown 文件加约二十个仅用标准库的 Python 脚本，供 Claude Code、OpenCode、Codex、Prime Agent 等 AI 编码工具使用。首次会话读取代码并生成互相链接的项目笔记，后续会话按任务检索所需笔记。按任务规模分 T0–T3 四档流程：小改动直接编辑加检查，新功能走规格、计划、编码、独立评审的多 agent 分工（architect/implementer/tester/reviewer/security）。无服务注册、无库依赖；可选项含 Java/.NET/Node.js/Python 参考笔记与法律笔记。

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

- 按关键词匹配任务并打印应读笔记的 Router 脚本
- T0–T3 分级流程与多角色 agent 分工（含独立评审）
- Hooks 可阻止部分高风险动作并按请求推荐笔记
- Workspace 桌面应用（Linux/macOS/Windows，含已构建副本）

## 适用场景

- 让 AI 编码工具跨会话记住项目决策与结构
- 为较大功能强制规格、计划与独立评审流程
- 给每个变更配备能暴露错误的检查或测试

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: CYPRESS is a set of files you add to your repository to change that. It works with the tool you already use: Claude
> L22: It also fits the process to the task. Changing a setting takes one edit and one check. A new feature gets a written
> L24: There is no service to sign up for and no library to import. CYPRESS is Markdown, plus about twenty Python scripts 

## 星数曲线

```mermaid
xychart-beta
    title "llopresto87/Cypress 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 128 --> 156
    line [130, 131, 132, 133, 134, 139, 140, 142, 145, 151, 153, 154, 154]
```

2026-11-26 130 → 2026-12-25 154（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `15151506ef3e` · [字段定义](../../DATASET.md)*
