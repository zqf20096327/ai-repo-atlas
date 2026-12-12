# llocuscompany/openkestrel

⭐ 5 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/llocuscompany/openkestrel) · [官网](https://llocus.cc/kestrel) · 组织维护

**LLM 部署优化与精度认证 CLI：为本地推理服务寻找更快且可认证的配置**

面向运行本地 LLM 服务的运维者，通过 kestrel CLI 在真实硬件与流量上对服务配置做基准测试。以同权重换设备/换注意力后端的回答差异作为客观噪声底线，候选配置需在至少 200 个配对任务上不劣于该底线才获得 HTML PASS 证书，未通过则回退到已通过的设置。支持回环代理录制真实流量为 JSONL 回放，在具备 RAPL/NVML 的 Linux 上记录每 token 焦耳。本仓库 Apache-2.0 开源，另提供可选授权的 Kestrel Frontier 插件接入长上下文原语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- swap-control 统计认证：候选配置需不劣于同权重内核交换的噪声底线才发 HTML 证书
- 回环透明代理录制真实流量（JSONL）并回放，避免仅依赖合成负载
- RAPL/NVML 主机上同时记录吞吐、延迟与每 token 处理器/GPU 焦耳
- 零第三方运行时依赖，纯 Python 标准库实现

## 适用场景

- 为本地 Ollama 或 vLLM/SGLang 部署寻找更快的配置并验证精度未受影响
- 用生产真实流量录制回放来做基准测试
- 在 GPU 机群上同时量化吞吐与能耗表现
- 导出 vllm/sglang/ollama/trtllm 的精确 CLI 启动参数 recipe

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L8: **Kestrel** is the open-source AI serving optimizer and statistical accuracy certifier from **llocus** — the frontie
> L10: Most serving tweaks come down to guesswork: flip flash attention, quantize the KV cache, tweak thread counts, and h
> L86: Every arm answers the same paired tasks. A candidate earns a **PASS** certificate (written as a self-contained HTML

## 星数曲线

```mermaid
xychart-beta
    title "llocuscompany/openkestrel 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-03 3 → 2026-12-12 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6ec04c5cd06a` · [字段定义](../../DATASET.md)*
