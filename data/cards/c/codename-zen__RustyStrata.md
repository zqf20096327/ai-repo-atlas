# codename-zen/RustyStrata

⭐ 4 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/codename-zen/RustyStrata) · 个人维护

**在显存装不下时运行大 GGUF 模型的 Rust 推理引擎**

RustingStrata 的修改分支，用 Rust 实现的 GGUF 推理引擎，提供本地聊天页面与 API 服务器。核心机制是 MoE 专家分流：高频专家放显卡，其余由 CPU 从内存运行，支持 CUDA/Vulkan 后端。本分支加入 RDNA 4 长提示读取优化、copy drafts 加速、KV cache 进内存、终端监控器与 Windows 一键配置包。需 Git 与 Rust 1.95+ 从源码构建，Windows 需先装 VS C++ Build Tools。服务器兼容 OpenAI 与 Anthropic API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MoE 专家分流：显卡跑高频专家、CPU 跑其余专家
- 服务器兼容 OpenAI 与 Anthropic API，可接入 Open WebUI/Jan/SillyTavern/Claude Code
- 终端监控器实时显示速度、GPU 负载、内存与最近请求
- 支持 CUDA、Vulkan、ROCm(HIP 实验) 多后端，不使用 ggml

## 适用场景

- 显卡显存不足以装下整个模型时用显存+内存混合运行
- 给本地代码编辑器或聊天前端提供一个 OpenAI 兼容的本地推理服务
- AMD RDNA 4 显卡上通过 Vulkan 运行 GGUF 模型
- 需要时把模型卸载释放显存给游戏，之后再加载回来

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  A Rust engine for GGUF files, with a chat page and an API server.
> L186: The server speaks the OpenAI and Anthropic APIs.

## 星数曲线

```mermaid
xychart-beta
    title "codename-zen/RustyStrata 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1510a6809262` · [字段定义](../../DATASET.md)*
