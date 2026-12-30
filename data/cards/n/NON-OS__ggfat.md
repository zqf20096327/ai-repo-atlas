# NON-OS/ggfat

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/NON-OS/ggfat) · [官网](https://nonos.software) · 组织维护

**在 Apple Silicon 上运行超内存 MoE 模型并带内核沙箱编码 agent 的本地 AI 工具**

面向 Mac（及 Linux）用户的本地 LLM 运行环境：自研引擎通过修补 llama.cpp，将 68 GB 量级的 GGUF MoE 权重流式从 SSD 读入按 RAM 定容的专家缓存，使 24 GB 内存机器可运行 180B 模型。附带编码 agent：拆分目标为里程碑、用项目自身测试判定完成、命令受 sandbox-exec/bubblewrap 内核沙箱限制，路径/审批/网络规则在 Lean 4 中形式化证明并有 6,301 例对照测试。网络访问默认封死、仅经 Tor 放行；暴露 OpenAI 兼容 chat 接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 修补 llama.cpp 从 SSD 流式读取 MoE 专家，24 GB 内存运行 68 GB 权重模型
- Lean 4 形式化证明沙箱路径/审批/网络规则，附 6,301 生成用例对照测试
- 编码 agent 以项目自身测试通过为完成条件，支持一键撤销
- 按内存自动推荐可运行模型，支持经 Tor 的强制网络隔离

## 适用场景

- 在不加内存的 MacBook 上本地跑大参数 MoE 模型
- 让 agent 在沙箱内对项目做代码修改并通过测试验收
- 在无云、无账号环境下对话或双模型 Council 审校
- 为本地编辑器和脚本提供 127.0.0.1 的 chat 兼容接口

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L9: Runs AI models bigger than your memory, with a coding agent that is only done when your tests pass.
> L72: **An agent for real projects.** It maps your code, looks up who uses a function before changing it, and works in sm
> L78: **Models bigger than your memory.** The NØNOS engine patches llama.cpp to stream a mixture-of-experts model from th

## 星数曲线

```mermaid
xychart-beta
    title "NON-OS/ggfat 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5ad0395e66da` · [字段定义](../../DATASET.md)*
