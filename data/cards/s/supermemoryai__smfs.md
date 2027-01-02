# supermemoryai/smfs

⭐ 497 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/supermemoryai/smfs) · [官网](https://smfs.ai) · 组织维护

**把 Supermemory 记忆暴露为本地文件系统供 AI 代理读写检索**

将 Supermemory 命名空间挂载为真实本地目录的文件系统工具，提供 mount/unmount/grep/status/sync 等命令；挂载目录内文件可正常编辑，写入后台上传，远端变更每 30 秒拉取。无标志的 grep 路由到语义索引，带标志则为字面匹配。另提供 @supermemory/bash TypeScript 包，为无本地文件系统的运行时（Cloudflare Workers、edge、浏览器代理）注入虚拟 bash 工具。安装支持安装脚本、源码构建（Rust 1.80+）与 Docker。使用需 Supermemory API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 挂载为真实目录，写入后台上传、远端 30 秒拉取同步
- 挂载内无标志 grep 自动走语义索引，带标志为字面匹配
- @supermemory/bash 虚拟 bash 工具适配无文件系统的运行时
- 支持 FUSE/NFS 双后端与 Docker、devcontainer 部署

## 适用场景

- 给 AI 代理挂载持久记忆目录并用 grep 做语义检索
- 在 Cloudflare Workers 或 edge 环境给代理接入虚拟 bash 工具
- 在编辑器或脚本中像操作本地文件夹一样读写云端记忆

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L5: Your Supermemory namespace, exposed as a filesystem. Read, write, and `grep` your memory like any local directory.
> L152: A TypeScript package (`@supermemory/bash`) for AI agents running where there is no local filesystem to mount onto:

## 星数曲线

```mermaid
xychart-beta
    title "supermemoryai/smfs 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2026-12-19", "2026-12-20", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 493 --> 499
    line [494, 495, 494, 495, 496, 498, 497, 497]
```

2026-12-03 494 → 2027-01-02 497（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `dbd0b208a2a3` · [字段定义](../../DATASET.md)*
