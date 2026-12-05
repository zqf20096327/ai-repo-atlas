# PyModel/verdict

⭐ 118 · Swift · MIT · 推送 2026-12-04 · [GitHub](https://github.com/PyModel/verdict) · [官网](https://verdict.pymodel.com/) · 组织维护

**在 Apple silicon Mac 本地运行 Decider 决策模型的菜单栏应用与 API 服务**

Verdict 是 macOS 菜单栏应用，在本地运行 Perplexity 的 Decider v1.3 模型（Flash 4B 与 27B），并在 127.0.0.1 提供 /v1/decisions API，返回 choice/score/noul 问题的概率分布，支持文本与图像输入。内置打了协议 v4 补丁的 llama.cpp server，官方 llama.cpp 尚不支持该版本。默认仅绑定回环地址，开启网络访问后可服务局域网内其他 Mac，可选 API key 或密码鉴权。要求 macOS 14+ 与 M1 及以上芯片；通过 dmg 安装包分发，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 Decider v1.3 并在 localhost 提供 Decisions API
- 内置带协议 v4 补丁的 llama.cpp server（非因果注意力与分块读取）
- 模型文件 SHA-256 校验下载，可选 HF token 提升限速
- 默认回环绑定、API key/密码鉴权、空闲自动卸载模型

## 适用场景

- 在 Mac 上为 AI agent 提供本地决策判定 API
- 在局域网内用一台 Mac mini 集中跑模型供其他机器调用
- 对文本或图像做 choice/score 类问题并直接获得概率分布输出

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Verdict is a macOS menu bar app that runs Perplexity's Decider v1.3 models (Flash 4B and flagship 27B) on your Mac 
> L13: API on `http://127.0.0.1:<port>/v1/decisions`. By default nothing leaves the machine: the server binds to the
> L25: - **Decider v1.3 support.** Bundles a llama.cpp server with the protocol v4 changes that v1.3 needs: non-causal

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/verdict 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 16 --> 127
    line [25, 118, 118]
```

2026-12-02 25 → 2026-12-05 118（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `7e9263c6da8c` · [字段定义](../../DATASET.md)*
