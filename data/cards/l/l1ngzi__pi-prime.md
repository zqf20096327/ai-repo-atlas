# l1ngzi/pi-prime

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/l1ngzi/pi-prime) · 个人维护 · 中文 README

**Pi 编码代理的核心 harness 强化扩展：更低成本、更快执行**

面向 Pi 编码代理的零运行时依赖扩展包：提供 Rust 原生 PTY 终端（会话保持、Ctrl+C 中断、后台任务）、无损文件读写、自适应代码模式、压缩后约束记忆、provider 传输修复与 TUI 改进，安装后自动替换 Pi 内置的 codemode 与 tool-search 扩展。README 附 Frontier Harness v1.1 基准（248 次试验）通过率、成本与缓存命中率数据。要求 Pi 1.5.x–1.8.x 与 Node.js ≥22.19.0，Windows 另需 PowerShell 7。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 原生 PTY 持久终端，支持交互 TTY、后台任务与会话跨 /reload 存活
- 安装自动替换 Pi 内置 codemode 与 tool-search 扩展，零运行时 npm 依赖
- 压缩后约束记忆：BM25 检索、分页读取与引用证据
- TUI 密钥视觉脱敏（API key/JWT/PEM 等），可经环境变量关闭

## 适用场景

- 为 Pi 编码代理替换默认终端与工具搜索扩展
- 降低长会话编码任务的 token 成本与超时次数
- Windows 上加速只读文件系统搜索命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A sharpened, zero-dependency core harness package for Pi.**
> L58: `pi-prime` keeps Pi's minimalist philosophy—no heavyweight orchestration loops or hidden sub-agents—and hardens the
> L69: - **Pi**: `@earendil-works/pi-coding-agent` `1.5.x–1.8.x`

## 星数曲线

```mermaid
xychart-beta
    title "l1ngzi/pi-prime 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 11
    line [3, 4, 6, 7, 8, 9, 10, 10]
```

2026-12-04 3 → 2026-12-31 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `436d340b3ef5` · [字段定义](../../DATASET.md)*
