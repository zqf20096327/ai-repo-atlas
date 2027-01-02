# opensetlabs/openset-llm

⭐ 2,065 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/opensetlabs/openset-llm) · 组织维护

**在普通 CPU 上本地运行 LLM 的推理引擎，提供 OpenAI 兼容服务**

面向无 GPU 环境的本地 LLM 推理引擎：基于 PrismML 的 llama.cpp 分支打补丁构建，内置三值权重内核（AVX-512 与 AVX2/AVX-VNNI 两条路径）、投机解码与融合注意力，附带 Bonsai 系列 2B 至 27B 模型的一键安装与切换。默认安装预构建二进制，无需克隆或编译；以 OpenAI 兼容 API 在 127.0.0.1:8080 提供服务，并带实验性聊天页。平台限定 Linux x86-64（或 WSL2），需要 AVX-512 或 AVX2；默认 27B 模型需 8 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 服务（/v1），支持流式与工具调用
- 三值权重内核与自投机解码，27B 在 8 vCPU/8 GB 下 17–20 tok/s（自报基准）
- 一行命令安装预构建引擎，`--model` 标志在 2B/4B/9B/27B 间切换
- `--multi N` 批量解码与 Agent 循环续读长 prompt

## 适用场景

- 在没有 GPU 的笔记本或云主机上本地跑 27B 模型
- 给 aider 等编码 Agent 提供本地 OpenAI 兼容后端
- 低成本批量做文本抽取、标注与路由

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L21:  API: OpenAI-compatible
> L115: The server speaks the OpenAI API at `http://127.0.0.1:8080/v1`, so the clients and agents you already use work
> L201: openset-llm is a patch set on PrismML's llama.cpp fork (pinned at `e3de715`), applied by `install.sh`:

## 星数曲线

```mermaid
xychart-beta
    title "opensetlabs/openset-llm 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1720 --> 3839
    line [3284, 3423, 3481, 3541, 3565, 3626, 3663, 2934, 2969, 2990, 2987, 3056, 1896, 1909, 1922, 1939, 1923, 1933, 1950, 1965, 1989, 1999, 2016, 2048, 2058, 2065, 2065]
```

2026-12-04 3,284 → 2027-01-02 2,065（-1,219）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `45b1c2076bac` · [字段定义](../../DATASET.md)*
