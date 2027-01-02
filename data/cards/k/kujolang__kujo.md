# kujolang/kujo

⭐ 40 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kujolang/kujo) · [官网](https://kujolang.ai) · 组织维护

**面向 AI 原生软件与本地自动化脚本的编程语言**

Kujo 是一门以 Rust 实现运行时的编程语言，定位为本地优先自动化、AI 原生软件与应用脚本。默认通过字节码 VM 执行，保留树遍历解释器用于兼容与调试；附带包管理器 Kennel 与官方包仓库。语言内置 AI 原生运行时机制：确定性请求哈希、离线 record/replay cassette、JSON Schema 校验、token 估算、密钥遮蔽、AI 专属出口能力控制、流式回调与多模态消息构建，而把 provider 路由、RAG 策略、agent 框架留给包生态。提供 macOS/Linux 安装脚本、六平台预编译二进制与 npm 包，源码构建需 Rust 1.89+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 ai_chat/ai_embedding/ai_tool_loop 等 AI 原语，共享 replay 与错误契约
- 无凭据的 ai_request_hash 与离线 cassette 回放，可在无 provider 凭据时运行示例
- --untrusted --allow-ai 最小权限能力控制与 AI 允许端点配置
- Kennel 包管理器、LSP、格式化器、测试运行器等完整工具链

## 适用场景

- 编写调用 AI 接口的本地自动化脚本并需要确定性回放测试
- 在不信任的脚本上通过能力控制运行最小权限 AI 调用
- 用带锁文件的工作流管理可复现的语言项目依赖

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L7: Kujo is a programming language for local-first automation, AI-native software,
> L117: Core AI-native runtime mechanisms are implemented for deterministic request hashing, offline record/replay cassett

## 星数曲线

```mermaid
xychart-beta
    title "kujolang/kujo 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 42
    line [16, 27, 35, 38, 39, 40, 40]
```

2026-12-24 16 → 2027-01-02 40（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0906bc880adf` · [字段定义](../../DATASET.md)*
