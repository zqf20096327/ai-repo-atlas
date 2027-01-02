# knoxchat/knoxcoder

⭐ 49 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/knoxchat/knoxcoder) · [官网](https://knoxos.com) · 组织维护

**面向企业的 VS Code 开源分支：内置治理型编码代理与本地记忆**

基于 Visual Studio Code 开源版构建的代码编辑器，保留工作台、调试器、终端、Git 与扩展宿主；不采用上游 Copilot/Chat/Agent Host 栈，也不发送 Microsoft 遥测。内置 Knox 编码代理作为系统组件随编辑器发布（可禁用、不可卸载），提供 Memory Brain 本地词法检索长期记忆（无 embeddings、无向量云）、独立于 Git 的检查点回滚、权限模式/工具策略/hooks/skills/subagents 等治理机制，以及默认关闭的 Recipes 流程复用。2.x 版本基于 Electron，3.x 正在用 Rust 重写、尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Memory Brain：工作站本地存储事实与决策，词法检索，无 embeddings/向量库/云索引
- 独立于 Git 的检查点：每轮改动前自动快照，可回滚文件与该轮知识，支持 bisect/cherry-pick/导出补丁
- 治理机制：权限模式、工具策略、hooks、skills、自定义 subagents、团队 bundle
- 许可为 GPL-3.0（上游 VS Code 文件保持 MIT）

## 适用场景

- 团队需要代理改动可回滚且记忆留存在本地工作站
- 企业通过策略与规则文件约束代理可执行的命令范围
- 在不采用上游 Copilot 栈的 VS Code 分支上运行编码代理

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: KnoxCoder is an enterprise code editor built on Visual Studio Code open source. It keeps the workbench, languages, d
> L7: The editing surface stays familiar. The product around it does not. Knox ships as a first-class system component, th

## 星数曲线

```mermaid
xychart-beta
    title "knoxchat/knoxcoder 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-18", "2026-12-20", "2026-12-28", "2027-01-02"]
    y-axis "stars" 47 --> 51
    line [49, 48, 49, 50, 49, 49]
```

2026-12-04 49 → 2027-01-02 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b1e5f4a49b4b` · [字段定义](../../DATASET.md)*
