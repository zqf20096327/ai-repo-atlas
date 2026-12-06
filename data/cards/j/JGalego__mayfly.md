# JGalego/mayfly

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/JGalego/mayfly) · 个人维护

**给个人用户的本地应用生成器：描述需求即生成并运行小 Web 应用**

Mayfly 是一个 Podman Desktop 扩展：用户用自然语言描述需求，模型生成 Hono/Node 应用的 routes.ts，Mayfly 负责登录（Dex+oauth2-proxy 的 OIDC）、健康检查、日志、容器设置与部署（podman kube play）。模型可接入 OpenAI、Hugging Face 等 OpenAI 兼容服务，或在本地以 llama.cpp 运行 GGUF 模型。生成代码先经无网络试运行检查，失败日志回传模型重试（最多三次）。限制：应用仅在本机唤醒时可用；本地模型跑 CPU 且 2GB 内存机器无法加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型只写 routes.ts，登录/健康检查/日志由固定契约提供，模型不可更改
- 生成代码经无网络、无特权试运行，失败日志回传模型最多重试三次
- 本地 GGUF 模型经 SHA-256 校验后在 Podman 内以 llama.cpp 运行，请求不出本机
- 容器以非 root、只读根文件系统、CPU/内存限额运行；镜像经 OPA/Grype/Sigstore 校验

## 适用场景

- 描述一个日常小工具，让 Mayfly 生成并在本机运行
- 通过 Tailscale 在手机上打开或生成应用
- 与亲友共享本地应用并按邮箱登录控制访问

## 场景标签

`代码生成` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L19: Describe what you need. Mayfly builds a small web app and runs it in Podman on your computer. The model writes the 
> L33: 2. Open **Mayfly → Settings → Models**. The default is OpenAI's `gpt-6.2-sol`. Add a key or choose another provider

## 星数曲线

```mermaid
xychart-beta
    title "JGalego/mayfly 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c79008418aac` · [字段定义](../../DATASET.md)*
