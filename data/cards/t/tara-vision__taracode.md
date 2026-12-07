# tara-vision/taracode

⭐ 51 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/tara-vision/taracode) · [官网](https://code.tara.vision) · 组织维护

**本地运行的 DevOps 与云 SI 助手 CLI，提供隐私优先的基础设施问答与操作**

Go 编写的命令行 DevOps/云 SI 助手，依赖同厂 taraengine 本地推理引擎运行，宣称数据不出本机。默认 investigate 只读模式，operate 模式下所有变更操作经策略门控：受保护目标硬拒绝、deny 模式、强制 dry run，工具按参数分类 read/mutate，输出做密钥脱敏并记录审计日志。自带公开 scoreboard，在 RTX 5090 与 Apple M4 Max 上以 33 个离线任务测量本地模型的 DevOps 任务通过率与速度内存。支持 llama.cpp 构建与 OpenAI 兼容服务路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- investigate/operate 双模式，变更经 protected targets、deny patterns 与强制 dry run 策略门控
- 工具按参数分类 read/mutate，密钥脱敏与审计日志
- 公开 scoreboard：本地模型 DevOps 任务通过率、速度与内存测量
- shell 命令的受保护路径与 kube context 级细粒度解析检查

## 适用场景

- 本地私密环境下向 AI 助手询问 Kubernetes/Terraform 基础设施问题
- 以只读模式排查集群与云部署问题
- 在策略门控下执行受控的基础设施变更操作
- 参考 scoreboard 选择适合本机内存的本地模型

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  DevOps & Cloud SI Assistant
> L5:  Runs locally on taraengine for complete privacy.
> L35: - **Privacy-first** - Runs fully local on taraengine, your data never leaves your machine

## 星数曲线

```mermaid
xychart-beta
    title "tara-vision/taracode 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-07 51 → 2026-12-07 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `abf257bd0b94` · [字段定义](../../DATASET.md)*
