# Azimml/onnx-graph-diff

⭐ 13 · Python · MIT · 推送 2026-10-09 · [GitHub](https://github.com/Azimml/onnx-graph-diff) · 个人维护 · 中文 README

**静态比对两个 ONNX 模型的 N:M 子图差异并给出等价性证明报告**

命令行工具，读取两个 ONNX 模型文件，在不运行模型的前提下对齐两张计算图，定位优化器改写（如 MatMul+Add 融合为 Gemm）产生的差异区域，并用独立等价性检查器按 opset 规则判定 proven/structural/rejected/unresolved 四种状态，输出 HTML/Markdown/JSON 报告。默认路由为确定性指纹匹配、无需 API key；另提供两条 LLM 路由（辅助锚点选择与 LLM 主导搜索），所有 LLM 提议均需经检查器重新验证。安装需 Python 3.10+，从 git clone 源码 pip install。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三条匹配路由：确定性指纹（默认）、LLM 辅助锚点选择、LLM 主导搜索
- 独立于匹配器的 opset 感知等价性检查器，内置 6 条已证明规则
- LLM 提议一律重新验证，等价性结论不由 LLM 声明
- 输出 standalone HTML 报告与机器可读 JSON sidecar，含 token/延迟统计

## 适用场景

- 验证图优化 pass 改写 ONNX 模型后语义是否保持
- 排查动态比对无法定位的具体改写差异
- 为无法证明的自定义融合算子留下 unresolved 待人工复核记录

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: **Statically compare two ONNX models and explain the N:M subgraph differences that a graph-optimization pass introdu
> L31: |**LLM-assisted anchor selection**|`--method llm`|The tool computes coarse anchor candidates deterministically, the
> L34: The deterministic route is the default and needs no API key. The two LLM routes are useful for the harder, unseen r

## 星数曲线

```mermaid
xychart-beta
    title "Azimml/onnx-graph-diff 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09"]
    y-axis "stars" 10 --> 14
    line [11, 13, 13]
```

2026-12-04 11 → 2026-12-09 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f5867347d25e` · [字段定义](../../DATASET.md)*
