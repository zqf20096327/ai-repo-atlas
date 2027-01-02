# thrashr888/agentkernel

⭐ 68 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/thrashr888/agentkernel) · [官网](https://thrashr888.github.io/agentkernel/) · 个人维护

**在隔离 microVM 沙箱中运行 AI 编码代理的 CLI/桌面工具**

agentkernel 提供在安全隔离沙箱中执行命令与运行 AI 编码代理的能力：自动检测运行时并选择对应 Docker 镜像（支持 14 类语言/工具），支持命名持久沙箱、三级安全配置档、SSH 证书免密接入、快照恢复、TOML 管道并行执行与模板环境。针对代理场景提供网络层密钥注入（凭据不进入 VM）与租户级 LLM 模型治理代理。提供 Homebrew 安装、桌面应用、HTTP API 服务（含 Bearer 认证与 Prometheus 指标）及 MCP 委托。全状态生命周期功能要求特定版本的 Firecracker 与 x86_64 Linux/KVM 宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测命令/项目文件/Procfile/配置文件并选择 Docker 镜像
- 网络层密钥注入：凭据不进入沙箱，按域名作用域绑定
- 主机侧 LLM 代理支持租户级模型白名单与治理审计
- 18+ 内置模板、快照恢复、TOML 管道与并行执行

## 适用场景

- 让 Claude Code 等 AI 编码代理在隔离沙箱中安全执行命令
- 为代理的 LLM API 密钥做网络层隔离注入
- 以 HTTP API 方式程序化管理沙箱与并行任务
- 用快照与持久沙箱支撑长时开发会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Run AI coding agents in secure, isolated microVMs. Sub-125ms boot times, real hardware isolation.
> L190: AI agents need API keys to call LLMs, but putting secrets inside sandboxes defeats the purpose of isolation. A com
> L169: The host-side LLM proxy can enforce tenant-scoped model allowlists before an

## 星数曲线

```mermaid
xychart-beta
    title "thrashr888/agentkernel 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-20", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 62 --> 69
    line [63, 64, 65, 66, 68, 68]
```

2026-12-04 63 → 2027-01-02 68（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `3bed71cbbe7a` · [字段定义](../../DATASET.md)*
