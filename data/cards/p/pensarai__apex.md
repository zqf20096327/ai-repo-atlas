# pensarai/apex

⭐ 341 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/pensarai/apex) · [官网](https://pensar.dev) · 组织维护

**在终端运行自主 agent 的渗透测试工具，产出漏洞发现**

Apex 是在终端运行的 TUI/CLI 渗透测试工具：以自主 agent 对目标执行黑盒与白盒测试，输出带严重度评分、证据与修复建议的发现，无需安全背景即可使用。支持 /operator 手动调查模式、持久化记忆跨任务积累，可通过 headless 命令接入 CI/CD，或使用 Pensar Console 在云端运行。模型接入支持 Ollama 本地模型、Hoonify、Inference.net 及自定义 OpenAI 兼容端点；可选在自带 Kali Linux 容器中运行，预配置渗透测试工具。仅限授权安全测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 黑盒/白盒 agent 渗透测试，输出严重度评分、证据与修复建议
- 支持 Ollama 本地模型自动发现，无需 API key
- headless CLI 可接入 CI/CD 与 evalgate
- OpenTelemetry/W&B Weave 追踪 agent 步骤、工具调用与 token 用量

## 适用场景

- 合并 PR 前跑 /pentest 检查漏洞
- 安全团队对大型攻击面做 agent 集群式测试
- 在 CI 中以 headless 命令自动化渗透测试流程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: AI-powered penetration testing using autonomous agents — directly in your terminal. Run blackbox and whitebox pentes
> L100: Headless commands accept `--model-provider ollama --model <ollama-model-name>`

## 星数曲线

```mermaid
xychart-beta
    title "pensarai/apex 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05"]
    y-axis "stars" 317 --> 343
    line [322, 319, 323, 324, 325, 326, 327, 328, 329, 330, 333, 337, 339, 341, 341]
```

2026-11-02 322 → 2026-12-05 341（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7664fd96ce54` · [字段定义](../../DATASET.md)*
