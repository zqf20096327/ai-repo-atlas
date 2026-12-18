# chang416/Qwen4-Max-Astra

⭐ 143 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/chang416/Qwen4-Max-Astra) · 个人维护 · 中文 README

**繁體中文无审查 Qwen4-35B-A3B 权重与工具链：8 GB 显卡本地运行**

基于 Qwen4-35B-A3B 的繁体中文本地化项目：仓库不含模型二进制，提供纯 CPU 的 FP32 正交合并工具（TSV-M + DAQ，合并 3 颗 Dense LoRA）、SHA-256 校验、Basalt v0.7.3 的 8 GB 显卡推理配置（resident-experts、NVFP4 KV、MTP），以及纯 stdlib 的 Cognition 3.0 代理脚本（双阶段温度、DeepConf 早停、工具置信度闸门、SQLite FTS5 记忆）。README 自述基准数据存于 benchmarks/results/，基底与 LoRA 均来自第三方公开仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 CPU 约 6 分钟的权重合并工具链（含 --self-test 与 SHA-256 验证）
- RTX 5060 8 GB + 32 GB RAM 的 Basalt 推理配置文件
- 纯 stdlib Cognition 3.0 代理与单元测试
- OpenCC 繁体字符与词组转换表

## 适用场景

- 在 8 GB 显卡上本地运行繁体中文模型
- 复现 LoRA 正交合并流程
- 获取 8 GB 显存的 MoE 推理引擎配置参考

## 场景标签

`微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L25: **Qwen4-Max-Astra（Formosa Edition）** 從 **權重層（FP32 TSV-M 三強正交融合＋DAQ 再量化）× 引擎層（Basalt v0.7.3 8 GB 駐留調校）× 代理層（Cognitio
> L76: 本倉庫不存放 32 GB 二進位模型檔，提供 **100% 公開可重現工具鏈**，一般家用電腦純 CPU 即可完成打包：
> L114: **Qwen4-Max-Astra (Formosa Edition)** overhauls **all 3 layers simultaneously** — **Pure-CPU FP32 TSV-M + DAQ Weig

## 星数曲线

```mermaid
xychart-beta
    title "chang416/Qwen4-Max-Astra 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 10 --> 155
    line [22, 92, 143]
```

2026-12-16 22 → 2026-12-18 143（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `6e37c6ea2946` · [字段定义](../../DATASET.md)*
