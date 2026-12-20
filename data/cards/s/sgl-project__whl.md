# sgl-project/whl

⭐ 28 · HTML · MIT · 推送 2026-12-19 · [GitHub](https://github.com/sgl-project/whl) · [官网](https://docs.sglang.io/whl/) · 组织维护

**SGLang 包的预编译 wheel 索引页，简化内核安装**

该仓库托管 SGLang 相关包的 wheel 索引页面，本身不是源码仓库，而是兼容 PEP 503 的包索引，用于分发预构建 wheel。用户可通过 pip 指定 index-url 安装特定 CUDA 版本的 sglang-kernel 包，或安装 nightly 构建版本；全部二进制 wheel 文件托管在 GitHub Releases 页面，可在线浏览。它服务于需要安装 SGLang 内核包的用户，安装方式依赖 CUDA 版本匹配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PEP 503 兼容的包索引页，分发预构建 wheel
- 提供指定 CUDA 版本（如 cu129/cu130）的 pip 安装通道
- 提供 nightly 构建版本安装
- 二进制 wheel 托管于 GitHub Releases

## 适用场景

- 为 SGLang 环境安装匹配特定 CUDA 版本的内核包
- 获取 SGLang 的 nightly 构建版本
- 浏览和下载可用的预编译 wheel 文件

## 场景标签

 · 领域:LLM 基础设施/推理框架生态

## 证据(README 行号)

> L5: This repository hosts the **wheel index page** for SGLang packages. It is not the source code repository — it serves
> L11:   pip install sglang-kernel --index-url https://docs.sglang.io/whl/cu129

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/whl 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-20"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-21 27 → 2026-12-20 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7bc2a15ba918` · [字段定义](../../DATASET.md)*
