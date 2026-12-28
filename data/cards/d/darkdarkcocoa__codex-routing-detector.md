# darkdarkcocoa/codex-routing-detector

⭐ 31 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/darkdarkcocoa/codex-routing-detector) · [官网](https://github.com/darkdarkcocoa/codex-routing-detector/releases/latest) · 个人维护

**检测 Codex 请求实际由哪个模型应答的 Windows/CLI 工具**

面向 Codex CLI/Desktop 用户的模型路由检测工具：向服务器发送探针请求，读取响应对象中的 model 字段，对比请求模型与实际应答模型，输出 REROUTED/ok/UNSUPPORTED 等判定；提供单次 Check、实时监控自身 Codex 会话的 Live monitor、以及基于 mitmproxy 的 Wire mode 三种方式。支持重复探测、控制模型对照、JSON 报告与退出码供脚本使用。需要已用 ChatGPT 账号登录的 Codex，数据仅保留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取服务器响应中的 response.model 字段判断实际应答模型
- Live monitor 通过本地代理逐条监听 Codex CLI 会话
- 支持重复探测、控制模型对照与 JSON/文本证据导出
- 提供 Windows exe 与 Python 3.8+ 两种运行方式

## 适用场景

- 怀疑请求的模型被静默替换时进行验证
- 长期监控自己的 Codex 会话中的模型路由
- 生成可上报的路由异常报告（含响应 id 与时间）

## 场景标签

 · 领域:LLM 基础设施/监控

## 证据(README 行号)

> L21: Codex always *says* it's using the model you picked. This app asks the **server** instead, and
> L159: **Check** runs the real `codex exec` with

## 星数曲线

```mermaid
xychart-beta
    title "darkdarkcocoa/codex-routing-detector 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 23 --> 32
    line [24, 26, 25, 27, 28, 29, 30, 31]
```

2026-11-29 24 → 2026-12-28 31（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `531cdf1c4350` · [字段定义](../../DATASET.md)*
