# rahatarch/brud

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/rahatarch/brud) · 个人维护

**在 Node.js 中嵌入的参与者权限内核，用于构建 Agent 运行时**

BrudOS 是一个可嵌入 Node.js 程序的内核：软件被拆分为独立的参与者（participant），内核为每个参与者提供不可伪造的身份，由 API 提供方决定谁可调用并逐次强制执行；非官方参与者在 WebAssembly 沙箱中运行，无操作系统访问权。内核自身不读写文件、不联网、不执行命令，核心服务无运行时依赖。提供 kernel/sdk/cli/daemon/protocol 五个包，daemon 以本地后台进程向编辑器、脚本与 AI Agent 提供分级调用权限。状态为 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 参与者的不可伪造身份与 API 逐调用权限强制
- 非官方参与者在 WebAssembly 沙箱中运行
- daemon 支持 UI 与 AI Agent 的分级调用权限
- 内核无运行时依赖，提供 npm 包矩阵

## 适用场景

- 构建插件系统并控制各插件可调用的 API 范围
- 作为 AI Agent 运行时的权限基座
- 托管不受信任代码并限制其系统访问

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: BrudOS is a kernel you embed in a Node.js program. You build your software as independent pieces called **participa
> L12: The kernel has no abilities of its own: it does not read files, use the network or run commands. Everything useful 

## 星数曲线

```mermaid
xychart-beta
    title "rahatarch/brud 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-07"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 45, 45]
```

2026-11-10 44 → 2026-12-07 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ef18271e10ff` · [字段定义](../../DATASET.md)*
