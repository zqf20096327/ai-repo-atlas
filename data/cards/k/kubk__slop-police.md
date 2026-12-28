# kubk/slop-police

⭐ 17 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kubk/slop-police) · [官网](https://www.npmjs.com/package/slop-police) · 个人维护

**检测 AI 生成代码残留（转发包装/死代码/重复）的 TS linter**

面向 TypeScript 项目的静态分析 linter，内置 11 条规则，检测纯转发函数、恒等类型别名、复制粘贴代码块、跨文件重复函数、未使用的导出/枚举成员/对象键/类成员、未解析导入等。先跨所有 tsconfig 项目链接全部用法再上报，因此能发现单文件 lint 无法检出的跨文件问题；支持 slop-police.json 配置、自定义插件规则、CI 集成与 ignore 注释。README 的动机明确指向 AI 编码助手造成的代码残留，并提供给 agent 的自动安装指令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 先链接全项目用法再上报，检出单文件 linter 无法发现的跨文件未用导出与重复函数
- 11 条内置规则，除 unused-class-members 外默认开启
- 支持 TypeScript/JavaScript 编写自定义插件规则并提供规则测试工具
- 提供可直接粘贴给 AI agent 的安装配置指令

## 适用场景

- 检查 AI 编码助手是否在代码库里留下了重复实现或无用包装
- 在 CI 中拦截死代码与未使用导出
- 大型 monorepo 跨包统计导出使用情况

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L7:  slop-police flags a function that just forwards, a variable that is just a rename, and a method that is never calle

## 星数曲线

```mermaid
xychart-beta
    title "kubk/slop-police 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ee5b83628394` · [字段定义](../../DATASET.md)*
