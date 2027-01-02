# cxlinux-ai/cx-core

⭐ 86 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/cxlinux-ai/cx-core) · [官网](https://cxlinux.ai/) · 组织维护

**面向 Ubuntu/Debian 运维人员的自然语言系统管理终端**

CX Linux 提供一个基于 WezTerm 的 GPU 加速终端（二进制 cx-terminal），核心是通过自然语言完成系统管理：cx ask 将提问转为预览命令、确认后执行；另有包安装查找、系统问答、错误修复、命令解释、apt/pip 依赖冲突预测等子命令。AI 引擎为 Rust 编写的本地编排层，支持下载约 5GB 本地离线模型，也可配置 Claude API 或 Ollama 作为后备。所有 AI 建议命令默认仅预览，需 -d 加 [y/N] 确认才执行。APT 包要求 Ubuntu 24.04（glibc 2.39），Debian 12 有 CI 最小包；其他平台可源码构建（未验证）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- cx ask：自然语言输入，输出预览命令，确认后才运行
- 本地约 5GB 离线模型，支持 --local 强制本地回答
- 子命令覆盖包安装、系统问答、错误修复、命令解释、依赖冲突预测
- Rust 编写的 AI 编排层，前端基于 WezTerm

## 适用场景

- 用英语提问让终端生成并执行系统管理命令
- 安装 CUDA 驱动等包时预览安装步骤再确认
- 查询系统状态如磁盘占用最大的软件包
- 离线环境下用本地模型回答系统问题

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L44: CX Linux is an AI-native operating system that simplifies system administration through natural language. It provid
> L59: **APT repo requirements:** the published `cx-terminal` package is built on Ubuntu 24.04 and requires `libc6 >= 2.39
> L110: - **AI Engine**: Custom Rust-based LLM orchestration

## 星数曲线

```mermaid
xychart-beta
    title "cxlinux-ai/cx-core 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2027-01-02"]
    y-axis "stars" 84 --> 87
    line [85, 86, 86]
```

2026-12-04 85 → 2027-01-02 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `02467359d01e` · [字段定义](../../DATASET.md)*
