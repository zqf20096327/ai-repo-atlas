# sigstore/model-transparency

⭐ 253 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/sigstore/model-transparency) · 组织维护

**为 ML 模型提供签名与验证的供应链安全库**

Sigstore 项目集合之一，聚焦 ML 供应链安全：对训练产出的模型生成可验证的完整性与来源声明。核心是 model-signing 库及 CLI，支持 Sigstore 签名（默认）、公钥/证书、PKCS #11 硬件设备三种方式，签名以 sigstore bundle（JSON 格式的 DSSE/in-toto 结构）存储，验证时重算模型文件哈希比对，并记录到 Sigstore 透明日志。提供 pip 安装包、Python API 供 ML 框架与模型仓库集成，可选 OpenTelemetry 追踪与 RFC 3161 时间戳。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 API 双形态：sign/verify/digest 子命令，API 供 ML 框架、流水线、模型仓库集成
- 三种签名方式：Sigstore（默认）、私钥/证书、PKCS #11 设备（URI 选 key）
- 签名事件写入 Sigstore 附加式透明日志，可做日志监控与包含证明校验
- 支持私有 Sigstore 实例（--trust-config）与 RFC 3161 时间戳

## 适用场景

- 模型发布方为训练产出的模型目录生成签名
- 模型使用方下载后校验签名身份与文件未被篡改
- CI 中通过 workload identity 自动签名模型工件

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: creating this collection of projects to strengthen the ML supply chain in
> L21: This project demonstrates how to protect the integrity of a model by signing it.
> L316: We offer an API which can be used in integrations with ML frameworks, ML

## 星数曲线

```mermaid
xychart-beta
    title "sigstore/model-transparency 星数(近 8 点)"
    x-axis ["2026-11-16", "2026-11-22", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-15"]
    y-axis "stars" 248 --> 254
    line [249, 250, 249, 250, 251, 252, 253, 253]
```

2026-11-16 249 → 2026-12-15 253（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `97030a3e9928` · [字段定义](../../DATASET.md)*
