# MrStumpson/live-weights-macos

⭐ 3 · C · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/MrStumpson/live-weights-macos) · 个人维护

**在 macOS 上读写运行中本地 LLM 实时内存权重的 C 工具**

单文件 C 程序，通过 task_for_pid + vm_read/vm_write 直接读写运行中本地 LLM 进程的 GGUF 权重内存，模型无需重载、重新量化或重启即可被检查与原地编辑。它是 Aero-by-AI 的 Linux 工具 live-weights 的 macOS 移植，将 /proc/<pid>/mem 访问层替换为 Mach 内核等价实现。提供 regions/read/write 三个子命令，需 root 权限运行，目标进程的 GGUF 权重需以 mmap 方式从文件加载（llama.cpp 默认模式）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个子命令：列出 VM 区域、读取进程内存、写入进程内存
- GGUF 张量到内存地址的映射工作流与验证方法
- 无需 macOS SDK 之外的依赖
- README 附带写入后验证（temperature-0 推理测试）与备份安全流程

## 适用场景

- 在不重启推理服务的情况下检查和修改运行中的模型权重
- 对 mmap 加载的 GGUF 张量做字节级读取与验证
- 让模型通过该工具编辑自身权重的实验

## 场景标签

 · 领域:本地 LLM 工具/系统编程

## 证据(README 行号)

> L3: Read and write the **live memory of a running local LLM** on macOS — no reload,
> L10: equivalent: `task_for_pid` + `vm_read` / `vm_write`.
> L26: `liveweight` is a single-file C program with three subcommands:

## 星数曲线

```mermaid
xychart-beta
    title "MrStumpson/live-weights-macos 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f66da32050bd` · [字段定义](../../DATASET.md)*
