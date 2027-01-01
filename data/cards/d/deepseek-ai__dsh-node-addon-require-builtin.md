# deepseek-ai/dsh-node-addon-require-builtin

⭐ 33 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/deepseek-ai/dsh-node-addon-require-builtin) · [官网](https://deepseek.com/harness/) · 组织维护

**让 Node-API 插件获取 Node 内部 requireBuiltin() 的原生组件**

DeepSeek Harness 的内部组件，提供两组 npm 包（node-addon-internal-loader 与 node-addon-require-builtin）及共享加载器：通过 N-API v9 入口在运行时探测 Node/V8 私有状态，使插件无需 --expose-internals 即可加载 Node 内部模块。internal-loader 版本仅允许 CJS/ESM loader 白名单，require-builtin 版本不限制模块 id；运行时校验不变量，不匹配即失败关闭。提供 macOS/Linux/Windows 各平台的 napi-v9 预编译包，并给出 Node 20-26 与 Electron 多版本的支持矩阵。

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

- 无需 --expose-internals 即可加载 Node 内部模块
- 运行时探测私有 Node/V8 状态并校验，失败时 fail closed
- 发布 internal-loader（白名单）与 require-builtin（无限制）两类产品
- 覆盖 Node 20/22/24/26 与多个 Electron 版本的预编译矩阵

## 适用场景

- Node-API 插件需要访问 internal/modules 的 loader 内部实现
- 在 Electron 主进程中使用依赖 Node 内部模块的原生组件
- CI 中对源码构建与预编译产物做后端一致性验证

## 场景标签

 · 领域:开发工具/Node.js 基础设施

## 证据(README 行号)

> L5: Node-API addons that obtain Node's internal `requireBuiltin()` without starting
> L8: These are not pure public Node-API implementations. Each addon is loaded
> L148: Both product families publish one `napi-v9` binary per supported platform,

## 星数曲线

```mermaid
xychart-beta
    title "deepseek-ai/dsh-node-addon-require-builtin 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-13", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 34
    line [26, 27, 28, 29, 30, 31, 32, 33, 33]
```

2026-12-02 26 → 2027-01-01 33（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `037f1f5e2d1e` · [字段定义](../../DATASET.md)*
