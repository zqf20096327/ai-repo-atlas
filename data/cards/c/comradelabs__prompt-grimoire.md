# comradelabs/prompt-grimoire

⭐ 6 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/comradelabs/prompt-grimoire) · 组织维护

**让开发者把 YAML 提示词模板编译成类型安全 ES 模块的构建工具**

面向 TypeScript/JavaScript 开发者的提示词模板构建工具：用 YAML 编写带变量 schema 的 Handlebars 模板，在构建时完成解析、校验与预编译，导入后即为带精确参数与返回类型的可调用函数。运行时仅携带 Handlebars runtime 与 Zod Mini 做输入校验，模板编译器不进入应用包。提供 Vite/esbuild/Rollup/Webpack 等 9 个打包器适配器、CLI 生成器与编程式 API。要求 Node.js >= 22.18（ESM）。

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

- 构建时用 Handlebars 预编译模板，运行时仅引入 handlebars/runtime.js 与 zod/mini
- 生成 .d.yml.ts/.d.yaml.ts 类型声明，导入的提示词具有精确参数与返回类型
- 编译期捕获未声明变量、非法块助手、循环 YAML 锚等问题
- 适配 Vite/esbuild/Rolldown/Rollup/Webpack/Rspack/Rsbuild/Farm/Bun，另带 CLI 与生成器 API

## 适用场景

- 在 TypeScript 项目中把提示词模板纳入类型检查与 CI
- 前端打包流程中以 ES 模块方式引用与管理提示词
- 提前生成产物供 tsc --noEmit 做类型检查

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Import `.prompt.yml` and `.prompt.yaml` files directly as typed ES modules.
> L16: `prompt-grimoire` lets you author prompts in YAML alongside a lightweight variable schema and import them straight 
> L18: - **Build-time precompilation** — templates are parsed, validated, and precompiled with Handlebars during the build

## 星数曲线

```mermaid
xychart-beta
    title "comradelabs/prompt-grimoire 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-05 5 → 2026-12-26 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9dcafdcaa355` · [字段定义](../../DATASET.md)*
