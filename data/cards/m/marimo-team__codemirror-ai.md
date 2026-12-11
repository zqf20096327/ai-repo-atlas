# marimo-team/codemirror-ai

⭐ 54 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/marimo-team/codemirror-ai) · [官网](https://marimo-team.github.io/codemirror-ai/) · 组织维护

**为 CodeMirror 编辑器添加 AI 内联编辑与补全的扩展**

一个 CodeMirror 扩展库，为编辑器接入 AI 辅助代码编辑能力：选中代码后通过快捷键请求 AI 修改建议，以可接受/拒绝的界面呈现；提供 nextEditPrediction 模块做下一编辑预测补全，promptHistory 模块记录提示历史。以 npm 包发布，开发者在自己构建的编辑器中引入并自行配置提示模板与补全触发方式，示例代码给出 aiExtension、nextEditPrediction、promptHistory 三个入口。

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

- 内联 AI 编辑建议及接受/拒绝交互界面
- nextEditPrediction 下一编辑预测补全模块
- promptHistory 提示历史模块
- 可自定义键盘快捷键

## 适用场景

- 在自建的 CodeMirror 编辑器中加入 AI 改写建议功能
- 为编辑器实现类似光标处的下一步代码补全
- 记录并复用编辑器内的 AI 提示历史

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: A CodeMirror extension that adds AI-assisted inline code editing capabilities to your editor (like Continue.dev and 
> L24: import { aiExtension } from '@marimo-team/codemirror-ai';

## 星数曲线

```mermaid
xychart-beta
    title "marimo-team/codemirror-ai 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-11-12 54 → 2026-12-11 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c64d450313ad` · [字段定义](../../DATASET.md)*
