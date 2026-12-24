# apposed/appose

⭐ 22 · Python · BSD-2-Clause · 推送 2026-12-02 · [GitHub](https://github.com/apposed/appose) · [官网](https://apposed.org) · 组织维护

**跨进程共享内存协作库，Java 调 Python 深度学习零拷贝**

以库形式提供的跨进程协作工具：基于 pixi/mamba/uv 等社区标准构建环境，在独立 worker 进程中运行脚本，通过 stdin/stdout 传递 JSON 请求与响应，NDArray 经命名共享内存缓冲实现跨进程零拷贝访问。内置 python_worker 与 GroovyWorker，实验性支持 Julia；任何遵循 worker 进程契约（HELLO 握手、EXECUTE/CANCEL 请求、LAUNCH/UPDATE/COMPLETION/FAILURE 响应）的程序均可接入。初始动机是从 Java 无拷贝地执行 Python 深度学习。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 跨 Java/Python/Julia 多语言进程协作，共享内存零拷贝传递 NDArray
- 内置 python_worker 与 GroovyWorker，兼容任何符合 worker 进程契约的程序
- 基于 pixi/mamba/uv/conda-forge/Maven 动态构建子进程环境
- 异步任务回调与进度更新（UPDATE/COMPLETION/FAILURE 协议）

## 适用场景

- 从 Java 应用中调用 Python 深度学习模型且不复制张量
- 为耗时任务创建隔离的子进程环境并异步接收进度
- 在多语言项目间共享大数组数据

## 场景标签

 · 领域:开发工具/进程间通信

## 证据(README 行号)

> L13: Appose is a library for interprocess cooperation with shared memory.
> L17: Appose was written to enable **easy execution of Python-based deep learning
> L18: from Java without copying tensors**, but its utility extends beyond that.

## 星数曲线

```mermaid
xychart-beta
    title "apposed/appose 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-18", "2026-12-24"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-25 20 → 2026-12-24 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `56dc63a286a4` · [字段定义](../../DATASET.md)*
