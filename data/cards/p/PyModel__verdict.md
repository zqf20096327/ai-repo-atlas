# PyModel/verdict

⭐ 220 · Swift · MIT · 推送 2026-12-12 · [GitHub](https://github.com/PyModel/verdict) · [官网](https://verdict.pymodel.com/) · 组织维护

**在 Apple silicon 上本地运行 Decider 决策模型的 macOS 菜单栏应用**

Verdict 是一个 macOS 菜单栏应用，在本机运行 Perplexity 的 Decider v1.3 模型（Flash 4B 与 27B），并在 localhost 提供 Decisions API（支持 choice/score/noul 问题，覆盖文本与图像输入）。应用捆绑带协议补丁的 llama.cpp server，首次启动时从 Hugging Face 下载模型并校验 SHA-256；服务器默认仅绑定回环地址，可开启网络访问供局域网内其他 Mac 调用，支持 API key 或密码认证。以 DMG 安装包分发，也可用 Xcode、CMake 从源码构建。需 M1 及以上芯片，不同量化模型对内存要求从 8 GB 到 64 GB 不等。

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

- 捆绑带 v1.3 协议补丁的 llama.cpp server，标准版 llama.cpp 不支持该协议
- API 默认仅绑定回环地址，可选开启局域网访问并配 API key/密码认证
- 支持文本与图像输入的 choice/score/noul 问题及 isolated 模式批量提问
- 模型下载校验 pinned SHA-256，应用通过 Sparkle 自动更新签名版本

## 适用场景

- 在 Mac 本地运行 Decider 模型并让 AI agent 通过 API 调用
- 局域网内多台 Mac 共用一台机器上的决策模型
- 对文本或图像做 choice/score 类问题并读取概率分布

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Verdict is a macOS menu bar app that runs Perplexity's Decider v1.3 models (Flash 4B and flagship 27B) on your Mac 
> L26:  attention in the full-attention layers and chunked readouts. Stock llama.cpp and Decider.app 0.1.0 do not support 
> L143: Any client of the Decisions API can use Verdict. To point a client at Verdict, set its base URL to

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/verdict 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 6 --> 239
    line [25, 118, 117, 120, 121, 219, 220, 220]
```

2026-12-02 25 → 2026-12-16 220（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c3673aa6ad2b` · [字段定义](../../DATASET.md)*
