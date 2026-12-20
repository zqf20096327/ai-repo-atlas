# arthurpanhku/j7scope

⭐ 21 · Python · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/arthurpanhku/j7scope) · 个人维护 · 中文 README

**自托管 LLM 内部表示观测工具：研究中英文 J-space 方向是否共享**

可自行部署的 LLM 内部表示实验平台：加载开放权重模型后，通过 J-lens（经输入-输出 Jacobian 将中间层残差流映射到末层解码）读出概念方向，支持 activation patching 干预，并把会话录制为可回放、可比较、带 provenance 的 Trace v1。前端提供 Gallery、逐 token Replay、Compare 与 Contrast Lab（含 permutation null、bootstrap CI）。提供 wheel 安装、mock 后端零 GPU 验证与 HF extra。当前为研究预览版，正式 Qwen 中英配对实验与 GPU 部署验证尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- J-lens 读出、activation patching 与可回放 Trace v1 录制
- Contrast Lab 提供打乱配对 null 基线、bootstrap CI 与同语言上限
- 零 GPU 静态 Gallery 站，trace 可导出 SVG/PNG/JSON/BibTeX
- 内置 CKA n≪d 基线偏高的统计陷阱提示与 Jacobian 数学校验脚本

## 适用场景

- 检验同一概念在中英文语境下激活的表示方向是否重叠
- 回放和比较已录制的模型内部读出实验并导出论文图表
- 在 CPU/小模型上先验证计算链路再投入 GPU 采集

## 场景标签

`LLM 可观测性` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L7: **可自行部署的 LLM 内部表示观测与实验工具。** 研究员可以在本地或云 GPU 上运行模型，实时查看 J-lens 读出、执行 activation patching，并把会话录制成可回放、可比较、带来源信息的实验产物。
> L15: J7Scope 的核心目标是让 LLM 内部表示实验可观测、可复现。首个研究问题是：同一概念在中英文语境中是否激活相近的 J-space 方向？平台用 J-lens 读出、干预和可回放的 trace 支持检验这一问题，也允许研究员
> L28: 服务面向个人研究者和受信任实验室：会话凭证隔离事件和录制，模型任务有界串行排队。当前仅支持 OpenAI 风格的**文本聊天子集**；tool calling、完整 agent 执行和任意模型兼容性不在本版承诺中。

## 星数曲线

```mermaid
xychart-beta
    title "arthurpanhku/j7scope 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-21 21 → 2026-12-20 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e00cec5dc0a9` · [字段定义](../../DATASET.md)*
