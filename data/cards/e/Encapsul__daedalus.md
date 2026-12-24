# Encapsul/daedalus

⭐ 28 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Encapsul/daedalus) · [官网](https://encapsul.netlify.app) · 组织维护

**把应用打包成单个自解压 Linux ELF 的 CLI 工具**

Rust 编写的 CLI，将应用目录与其运行时打包为一个自解压二进制（stub + zstd tar payload + metadata + footer），目标机直接执行该文件即可，无需 Docker daemon 或单独安装运行时；产物运行于 Linux，CLI 构建于 Linux/macOS/Windows。内置按标记检测十余种运行时（Python/Node/Rust/Ollama 等）、Ed25519 默认签名、可选 AES-256-GCM 加密、SHA-256 完整性校验、SISR 增量更新与 Linux 命名空间隔离。首次启动因解压比 AppImage 慢。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件自解压产物：stub+payload+metadata+footer，运行时可选嵌入
- 支持十余种运行时检测：Python、Node、Deno、Rust、Go、Ollama 等
- Ed25519 签名默认开启，SHA-256 校验，可选 AES-256-GCM 加密
- SISR 增量更新与 Linux namespaces/seccomp 隔离

## 适用场景

- 把 Web 服务或 CLI 工具打包成单文件分发给 Linux 用户
- 离线/气隙环境交付包含运行时的应用
- 为 Ollama 模型应用打包权重与推理入口（需自行获取权重）

## 场景标签

 · 领域:开发工具/软件分发打包

## 证据(README 行号)

> L12: daedalus packages an app into one self-extracting binary. The file carries a
> L103: |Ollama|`Modelfile`, `models/*.gguf`, `ollama` in `package.json`, or `DAEDALUS_OLLAMA=1`|`ollama serve`|Detection.
> L82: - **Scaffold**: `examples/offline-health-agri` is a standard-library script plus a `Modelfile`. It does not contain

## 星数曲线

```mermaid
xychart-beta
    title "Encapsul/daedalus 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-25 28 → 2026-12-24 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `624af0112da6` · [字段定义](../../DATASET.md)*
