# sedulustech/jint

⭐ 25 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/sedulustech/jint) · [官网](https://jint.sh) · 组织维护

**面向 agent 开发流程的可扩展语义 linter**

jint 用 Tree-sitter 构建代码状态，将用户自定义规则交由模型端点分类，再经每条规则的回调把分类值转为可操作的输出，验证语法检查无法覆盖的命名、意图、错误处理与注释。定位为 agent 自纠错的验证环节：agent 读取其发现并改正代码。规则按领域打包（comments/complexity/errors/naming/security 等），支持 TS/JSON 配置、自定义 tree-sitter 语法接入、磁盘缓存、本地 UI 面板与 agent skills 导出。二进制内置 Bun 运行时，Linux 仅依赖 glibc。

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

- Tree-sitter 状态构建 + 模型端点分类 + 回调输出三段式管线
- 规则按领域打包，无默认规则集，config 必须显式指定
- bring-your-own-grammar 机制接入任意 tree-sitter 语法
- 内置虚拟模块与 Bun 运行时，无需本地 JS 运行时即可写 .ts 规则

## 适用场景

- 在 CI 中对变更集运行语义规则检查（git diff 管道到 jint run paths）
- 让 agent 依据 lint 发现自我修正代码
- 为团队代码规范编写并校准自定义规则
- 用本地 UI 面板校验规则对代码单元的适用性

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: `jint` constructs state with Treesitter, and classifies the state against a set of user defined rules using a provid
> L13: `jint` is the first step: it verifies what a syntax check cannot see (naming, intent, error handling, comments), an

## 星数曲线

```mermaid
xychart-beta
    title "sedulustech/jint 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-27", "2026-12-29"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-30 24 → 2026-12-29 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5cbc4ce493ac` · [字段定义](../../DATASET.md)*
