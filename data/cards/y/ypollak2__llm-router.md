# ypollak2/llm-router

⭐ 139 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ypollak2/llm-router) · 个人维护

**给 AI 编码工具做的 LLM 路由器：免费/本地模型先答，节省订阅额度**

挂接到编码工具自身的生命周期（hooks/MCP），在宿主模型读取提示词前先用免费或本地模型生成草稿答案，只有需要时才沿链路上溯到付费模型；支持 Claude Pro/Max 订阅下无 API key 运行，含熔断降级、含密钥提示词仅走本地回环 Ollama、会话结束成本汇总等机制。默认回答为建议性，零 Claude 模式需显式开启。通过 PyPI 安装，提供 `llm-router install --host <名称>` 接入各宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hooks 在宿主模型读取前拦截提示词，正则启发式先行分类
- 无 API key 可用（Claude 订阅 + MCP 工具 + 本地模型）
- 含密钥的提示词仅发送到本地回环 Ollama 或拒绝处理
- 熔断器自动跳过失败/限流的提供商，状态行显示路由与健康

## 适用场景

- Claude Pro/Max 用户减少额度被简单问题消耗
- 让部分编码提示词走免费或本地模型
- 统一管理多个 AI 编码工具的路由与成本统计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  llm-router hooks into your coding tool's own lifecycle, reads each prompt before the
> L62: Works with **no API keys** on a Claude Pro/Max subscription — routing goes
> L116: draft from a free/local model first, then walks up the chain toward paid

## 星数曲线

```mermaid
xychart-beta
    title "ypollak2/llm-router 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 129 --> 141
    line [130, 131, 133, 134, 135, 136, 138, 139, 140, 139, 139]
```

2026-11-26 130 → 2026-12-25 139（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `14d797da0093` · [字段定义](../../DATASET.md)*
