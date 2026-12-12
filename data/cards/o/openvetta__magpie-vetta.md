# openvetta/magpie-vetta

⭐ 3 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/openvetta/magpie-vetta) · [官网](https://github.com/openvetta/open-vetta) · 组织维护 · 中文 README

**Vetta 官方 Magpie 插件：接入 Magpie 模型、MCP 与 Skills**

由 Vetta 团队维护的 Magpie 官方插件，在 Vetta Desktop 的 Agents 页开关即可接入或移除 Magpie 的模型（含路由组），写入 `providers.magpie` 配置并附带 Vetta 专属密钥与 User-Agent 标记；同时通过 Library 向 Vetta 分发全局指令（AGENTS.md）、MCP 服务器和 Skills，沿用 Magpie 的资源分配、冲突处理与撤回机制。需 Vetta 0.6.27+；可从插件发现页安装，或用 pnpm 从源码构建后经 magpie plugin add 本地安装。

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

- Agents 页一键开关，模型配置写入/还原
- Library 分发全局指令、MCP 服务器与 Skills 到 Vetta 目录
- Vetta 专属密钥与 User-Agent 标记区分请求来源
- GitHub Actions trusted publishing 发布到 npm 并附 provenance

## 适用场景

- 在 Vetta 中直接选用 Magpie 提供的模型与路由组
- 把 Magpie Library 的全局指令和 MCP 配置同步到 Vetta Agent 目录
- 关闭开关后自动还原配置，移除 Magpie 接入

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Vetta 官方维护的 Magpie 插件，为 Vetta Desktop 提供 Magpie Agent 集成，随 Vetta 版本同步更新。在 Magpie 的 Agents 页打开 Vetta，Magpie 的模型就会出现在 
> L46: 需要 Vetta 0.6.27 及以上版本。Vetta 从这个版本起认得 Magpie 写入的模型配置，并把 Magpie 作为唯一入口：之前在 Vetta 设置里启用的 Magpie 会在升级后首次启动时移除，并弹窗提示改在 M

## 星数曲线

```mermaid
xychart-beta
    title "openvetta/magpie-vetta 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `094674745734` · [字段定义](../../DATASET.md)*
