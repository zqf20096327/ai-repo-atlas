# openai/mcpfs

⭐ 4,410 · Rust · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/openai/mcpfs) · 组织维护

**把 MCP 服务器挂载为只读文件系统的开发者工具**

由 OpenAI 发布的 Rust 工具，将一个或多个 MCP 服务器的资源、技能与工具目录暴露为只读文件系统：本地通过 Linux FUSE 挂载，或经 vhost-user virtio-fs 提供给 Linux 虚拟机。工具以 Bash 脚本形式出现，可用普通 Unix 工具打开与执行，支持命名选项或 JSON 传参、目录内子串搜索、多服务器命名空间合并。README 声明其为开发者演示、非生产就绪，仅限配合受信任的 MCP 服务器使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- FUSE 本地挂载与 vhost-user virtio-fs 虚拟机共享两种适配器
- 工具映射为可执行 Bash 脚本，支持命名选项、stdin/参数 JSON 与 --pretty 输出
- 多服务器合并挂载，冲突路径用服务器名前缀区分
- 目录快照本地搜索，含 --tools/--resources/--skills 范围开关

## 适用场景

- 在终端里用 ls/grep 等工具浏览 MCP 服务器的资源与技能
- 把 MCP 工具当 shell 命令调用并组合进脚本管道
- 在 QEMU 虚拟机内以只读文件系统访问宿主侧 MCP 服务器

## 场景标签

 · 领域:开发者工具/MCP 基础设施

## 证据(README 行号)

> L3: Expose one or more MCP servers as a read-only filesystem. Mount it locally with Linux FUSE or serve it to a Linux gu
> L125: - **Tools** are executable Bash scripts. Open one as text to read its name, description, and schemas in comments a

## 星数曲线

```mermaid
xychart-beta
    title "openai/mcpfs 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 4792
    line [49, 126, 203, 1473, 2512, 3029, 3592, 3725, 3831, 3870, 3921, 3976, 4008, 4054, 4080, 4106, 4141, 4171, 4189, 4202, 4231, 4250, 4264, 4283, 4312, 4361, 4361]
```

2026-12-03 49 → 2027-01-02 4,361（+4,312）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `6559e7c5075b` · [字段定义](../../DATASET.md)*
