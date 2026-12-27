# akasecurity/ai-tc

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/akasecurity/ai-tc) · [官网](https://akasecurity.github.io) · 组织维护

**为 agent 会话做本地安全扫描的 guardrails 插件与 CLI**

AI Traffic Control 在 agent 会话的事件链路上设置单一控制点：prompt、工具调用、响应与文件读取先经本地规则包扫描，再按 monitor/warn/redact/block/exception 五种策略处置。检测以 regex 为主，辅以 Luhn 校验、Shannon 熵等验证器降低误报，覆盖密钥、PCI、PHI/PII 与危险命令。以 Claude Code/Claude Desktop 插件和独立 aka CLI 形式提供，日志写入本地 SQLite，默认不上传数据；但默认安装无任何规则设为 redact/block，本地库会存原始内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种策略结果：monitor/warn/redact/block/exception，可在面板按规则或类别升降级
- 检测以 regex 为主，Luhn 校验与 Shannon 熵验证器减少误报
- 全部记录写入本地 SQLite（~/.aka/data/aka.db），检测运行不外发数据
- aka CLI 为自包含二进制，内置运行时，无需 Node.js

## 适用场景

- 阻止 agent 会话中的密钥、卡号等敏感数据外泄
- 拦截 curl 管道执行、rm -rf 等危险命令
- 企业通过 aka attach 将设备接入自建控制面审计 agent 活动

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10:  Every event in an agent session runs through one control point before it takes effect.
> L12:  Prompts, tool calls, responses and file reads, scanned against your rule packs on your machine. Open source, by AK
> L139: prompt · tool call · response · file read   →   ai-tc policy engine   →   monitor · warn · redact · block · except

## 星数曲线

```mermaid
xychart-beta
    title "akasecurity/ai-tc 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a92fd38097a0` · [字段定义](../../DATASET.md)*
