# ChunelFeng/CGraph

⭐ 2,330 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ChunelFeng/CGraph) · [官网](http://www.chunel.cn) · 个人维护 · 中文 README

**给 C++/Python 开发者的无依赖 DAG 并行调度框架**

基于纯 C++11 标准库编写的图流程（eDAG）执行框架，通过 GPipeline 调度实现依赖节点依次执行、非依赖节点并发执行，支持暂停、恢复、超时、条件、循环等控制逻辑；使用者继承 GNode 并实现 run() 方法即可完成任务的图化执行。无任何第三方依赖，兼容 MacOS/Linux/Windows/Android，提供 Python 包 pycgraph，另有 C#、Java、Go 等同接口衍生项目。安装方式包括 pip 与源码编译，另有 dockerfile。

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

- 纯 C++11 标准库实现，无任何第三方依赖，跨平台
- GPipeline 调度：依赖串行、非依赖并发，支持暂停/恢复/超时
- 提供 Python 版本 pycgraph，支持 C++/Python 混合编程
- 提供 aspect 切面、message 消息、event 事件、perf 性能分析等机制

## 适用场景

- 把多线程任务按依赖关系编排成流水线执行
- 用 Python 快速构建并行计算 pipeline
- 在后处理/推理服务等场景做任务调度与并发控制

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: > CGraph is a cross-platform D irected A cyclic G raph framework based on pure C++ without any 3rd-party dependenci
> L18: >You, with it, can build your own operators simply, and describe any running schedules as you need, such as depende

## 星数曲线

```mermaid
xychart-beta
    title "ChunelFeng/CGraph 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2319 --> 2331
    line [2322, 2321, 2320, 2321, 2320, 2321, 2322, 2323, 2324, 2323, 2324, 2325, 2326, 2327, 2329, 2330, 2330]
```

2026-11-29 2,322 → 2026-12-28 2,330（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `5846bb15d85c` · [字段定义](../../DATASET.md)*
