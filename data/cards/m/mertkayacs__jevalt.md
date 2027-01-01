# mertkayacs/jevalt

⭐ 47 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/mertkayacs/jevalt) · [官网](https://jevalt.mertkayacs.com) · 组织维护

**英/土/德三语 4B 决策模型，为每个选项输出概率**

JevAlt 包含三个开源权重 4B 决策模型（Deem-4B 英语、Karar-4B 土耳其语、Wähler-4B 德语），输入情境与候选选项后经一次前向传播输出每个选项的校准概率。仓库提供 jevalt 服务器与命令行（serve/ask）、LoRA 训练与 GGUF 导出代码，API 兼容 Jev 的 POST /v1/systemone 格式。Q4_K_M GGUF 构建在 CPU 上约 3 GB 内存即可运行，GPU 为可选项；支持 abstain、coverage、reasoning 等可选扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个开源权重 4B 模型分别覆盖英语、土耳其语、德语
- choice/score/noul 三种问题类型，一次请求可含多问
- Q4_K_M GGUF 构建在 CPU 上约 3 GB 内存运行
- API 兼容 Jev 的 POST /v1/systemone 格式，响应为 Jev 形状

## 适用场景

- 给工单或请求自动分配处理团队
- 对书面政策条目做合规判断并给出概率
- 为钓鱼邮件过滤提供带置信度的隔离决策
- 在 CPU 环境本地运行小模型做选项决策

## 场景标签

 · 领域:AI 模型/决策推理

## 证据(README 行号)

> L33: JevAlt is a set of three open-weights 4B decision models: Deem-4B for English, Karar-4B for Turkish and Wähler-4B f
> L94: - `jevalt serve` runs a GGUF build with llama.cpp or the full weights with Transformers (`--backend hf`), and `jeva

## 星数曲线

```mermaid
xychart-beta
    title "mertkayacs/jevalt 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-12", "2026-12-09", "2026-12-17", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 51
    line [7, 8, 9, 10, 40, 41, 40, 41, 43, 47, 47]
```

2026-11-02 7 → 2027-01-01 47（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bb1e18bb9bb7` · [字段定义](../../DATASET.md)*
