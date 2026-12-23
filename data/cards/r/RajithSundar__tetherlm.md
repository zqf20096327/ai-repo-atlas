# RajithSundar/tetherlm

⭐ 4 · TypeScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/RajithSundar/tetherlm) · [官网](https://github.com/RajithSundar/tetherlm) · 个人维护

**把插在 USB 的 Android 手机变成编码代理的本地 MCP 副处理器**

TetherLM 是一个 MCP 服务器，将 Claude Code、Cursor 等编码代理的重上下文工作（读取崩溃日志、扫描大目录）卸载到通过 USB-C 连接的 Android 手机上运行：本地先脱敏，再经 127.0.0.1 ADB 隧道把文本送入手机 NPU 上的 llama-server，返回精简摘要。提供 5 个 MCP 工具（compress_log、triage_files、private_summarize、private_diff、vault_status）、CLI（init/serve/hud/bench/doctor/stop）与工作区沙箱、温度/电量保护机制。通过 npm 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 5 个 MCP 工具：日志压缩、文件分诊、私密摘要、diff 审计、设备状态
- 本地两遍脱敏：PC 端结构化凭证/高熵 token 清洗 + 手机端响应二次脱敏
- 后端自动回退链 HTP0→GPUOpenCL→CPU，含空闲 10 分钟自动卸载与过热/低电量断路器
- 内置威胁模型（SECURITY.md）、工作区沙箱与 CLI HUD 监控

## 适用场景

- 调试时避免把含密钥的崩溃日志整段发送到云端 API
- 在不占用笔记本内存的情况下让编码代理处理大文件摘要
- 提交前用 private_diff 检查未提交 diff 中的密钥泄漏

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: TetherLM is an MCP server that offloads heavy context work from Claude Code, Cursor, or Antigravity to an Android ph
> L11: When a coding agent inspects a long crash log or scans a large directory, it sends thousands of noisy lines and any
> L44: 3. The scrubbed text travels over a local `127.0.0.1` USB port forward to your phone's Qualcomm Hexagon NPU (fallin

## 星数曲线

```mermaid
xychart-beta
    title "RajithSundar/tetherlm 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-20", "2026-12-23"]
    y-axis "stars" 3 --> 6
    line [4, 5, 4, 4]
```

2026-12-04 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b3d06c8d4eb6` · [字段定义](../../DATASET.md)*
