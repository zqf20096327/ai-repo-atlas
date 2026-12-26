# fajarhide/killslop-anything

⭐ 3 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/fajarhide/killslop-anything) · [官网](https://www.npmjs.com/package/killslop-anything) · 个人维护

**用 109 条规则检测并修整 AI 生成文风的 lint 工具**

以 npm CLI 形式分发的规则型 linter：对英文/印尼文/简繁中文/日文散文、commit 信息、PR 描述、多种语言源码注释及 Web UI 代码检查机器生成文风模式，输出行号、规则名与命中短语，并给出 0-100 分数。不调用任何模型，完全离线运行；机械性替换由内置 fix 命令完成，改写交由用户已有的编码 agent 配合 skill 完成。跳过代码块、行内代码与 URL，提供 GitHub Action、commit hook、JSON 输出与 --max-score 门禁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 109 条规则覆盖 4 种语言的散文、commit、PR、代码注释与 UI 代码
- 离线规则匹配，不调用模型，配合编码 agent 完成改写
- 提供 GitHub Action、commit hook 与 diff+分数前后对照证明修改
- 检查词包按文件类型与语言自动选择，支持 --json 与退出码门禁

## 适用场景

- 提交前检查 commit 信息和 PR 描述里的 AI 文风
- 在 CI 中对新增代码行做 slop 门禁
- 让编码 agent 按规则改写 README 并展示 diff
- 检查 Go/Rust/TS 等源码注释里的 AI 痕迹但不改动程序行为

## 场景标签

 · 领域:开发者工具/代码与文本质量

## 证据(README 行号)

> L16: Every finding names the line, the rule, and the exact phrase. Rewriting is left to the coding agent you already use
> L108: - **Pack selection**: git messages get `commit`; UI files (`.css`, `.scss`, `.html`, `.vue`, `.svelte`, `.astro`) 

## 星数曲线

```mermaid
xychart-beta
    title "fajarhide/killslop-anything 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d2c253d74b3a` · [字段定义](../../DATASET.md)*
