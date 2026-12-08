# davide-troiani/moeshift

⭐ 166 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/davide-troiani/moeshift) · 个人维护

**在 Apple Silicon 上以 SSD 流式读取方式本地运行超出内存的 MoE 大模型**

MoEShift 面向 Apple Silicon Mac 用户，将完整 MoE 模型保存在 SSD 上、运行时按需读取所需部分，使 24 GB 内存的机器可运行 35B 级模型，同时为其他应用保留内存。提供 setup wizard 选择模型并下载准备文件，启动 localhost 服务器暴露 OpenAI 兼容 API（127.0.0.1:8080/v1），可配合 OpenCode 等 OpenAI 兼容客户端使用；单次处理一个推理请求。通过 Homebrew 安装，内置基准测试流程并收集用户实测结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSD 流式加载：完整模型存于 SSD，按需读取所需部分
- 提供 setup wizard 下载模型并启动 OpenAI 兼容 localhost 服务器
- 三个 wizard 预设均支持 SSD streaming，其他 GGUF 模型可直接加载
- 内置基准测试流程并收集不同配置 Mac 的实测分享

## 适用场景

- 在内存有限的 Mac 上本地运行超过物理内存的 MoE 模型
- 为 OpenCode 等编码代理提供本地 OpenAI 兼容 API 后端
- 在不影响编辑器、浏览器的前提下运行本地助手

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Run a local language model that’s bigger than your Mac’s memory.**
> L5: On Apple Silicon, MoEShift keeps the full model on your SSD and reads the
> L31: and starts a localhost server that handles one inference request at a time.

## 星数曲线

```mermaid
xychart-beta
    title "davide-troiani/moeshift 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 38 --> 177
    line [49, 83, 96, 107, 116, 119, 120, 122, 123, 126, 127, 128, 129, 131, 138, 144, 148, 151, 152, 154, 155, 160, 166, 166]
```

2026-11-08 49 → 2026-12-08 166（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b35ae4986d3e` · [字段定义](../../DATASET.md)*
