# yan-mc/dsh-normify

⭐ 140 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/yan-mc/dsh-normify) · 个人维护 · 中文 README

**给 DSH（DeepSeek Harness）用的架构树插件：先建图后编程**

Normify 是 DeepSeek Harness（DSH）的插件，提供 normify-gen 技能与 7 个原语工具（旧版 31 个工具名可经 legacyTools 过渡），让 AI 把仓库分析成分形模块树结构数据；确定性引擎负责三层校验（L1 写时 / L2 全项目 / L3 冻结构建）、编译出 tree.json 等五件产物及 sha256 回执链，并渲染零依赖的单文件交互式架构图。通过 change_open → brief → check → 实施 → close 的伴随式流程强制 0 error 收尾，用指纹漂移检测保持代码与架构图同步。仅支持 DSH 0.2.x/0.3.x 运行时。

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

- 7 个原语工具 + normify-gen 技能，按 op 分派，legacyTools 可过渡旧 31 工具名
- 三层校验 fail-closed：写时校验、全项目 validate、构建 0 error 门禁
- 单文件 HTML 交互架构图：逐层下钻、API 直连箭头、深链接、中英切换
- 伴随式开发流程：计划态建树、drift 漂移检测、change close 强制 0 error

## 适用场景

- 为现有仓库生成并持续维护与代码同步的架构图
- 让 AI 改代码前先看模块契约与影响面（brief）
- 用 policy.yml 强制依赖方向、禁依赖与无环等架构规则

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L16: Normify 是 **DeepSeek Harness（DSH）插件**，也是**一套写给 AI 用的开发流程**：
> L21: - **给引擎的**：零容忍校验（L1 写时 / L2 全项目 / L3 冻结）+ 确定性编译（`tree.json` 等五件产物 + `receipt.sha256` 回执自证链）

## 星数曲线

```mermaid
xychart-beta
    title "yan-mc/dsh-normify 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 131 --> 141
    line [132, 134, 135, 136, 137, 138, 139, 140, 140]
```

2026-11-24 132 → 2026-12-23 140（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `79f189821dff` · [字段定义](../../DATASET.md)*
