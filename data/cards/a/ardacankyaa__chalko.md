# ardacankyaa/chalko

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/ardacankyaa/chalko) · [官网](https://ardacankyaa.github.io/chalko/) · 个人维护

**为编码 agent 提供完成门禁：agent 停止前运行项目检查并回传失败**

以 CLI 与 Stop hook 形式嵌入现有编码 agent 工作流：当 Claude Code、Codex 或 Antigravity 中的 agent 尝试停止时，运行授权的项目测试与构建检查，并核验渲染 UI（对比度、触控目标、溢出）、声明内容、浏览器旅程、安全扫描与数据质量等证据，将失败项发回同一 agent 会话，并限制继续轮次、评审调用与 token 预算。默认确定性检查不调用模型，源码评审与视觉评审为可选项。通过 GitHub Releases 的 tgz 安装，需 Node.js 22+ 与 Git，未发布到 npm registry。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Stop hook 在同一 agent 会话内回传失败项，支持 Claude Code/Codex/Antigravity
- 默认确定性检查不调用模型，可选模型评审（源码/视觉）
- 渲染 UI 检查测量 WCAG AA 对比度、触控目标、溢出等并定位失败元素
- 离线安全扫描支持文本/JSON/SARIF 输出，可作门禁检查

## 适用场景

- 让编码 agent 交付前自动通过测试、构建与 UI 可访问性检查
- 为 agent 会话设置继续轮次与 token 预算上限
- 对 agent 修改的代码做可选的模型源码评审与截图视觉评审
- 无需 agent 时以 CLI 任务形式运行同样的检查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: **The completion gate for coding agents.**
> L13: When a coding agent tries to stop, Chalko runs authorized project checks and inspects configured evidence, such as 
> L15: - **Runs inside the agent you already use.** Claude Code, Codex and Antigravity call Chalko through their Stop hook

## 星数曲线

```mermaid
xychart-beta
    title "ardacankyaa/chalko 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ef1c6142de07` · [字段定义](../../DATASET.md)*
