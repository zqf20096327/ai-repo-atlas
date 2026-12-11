# HIT-Champion/Signet

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/HIT-Champion/Signet) · [官网](https://signet.htechcs.com) · 组织维护

**为学校/机关等小机构提供可自托管的电子办公与数字底座平台**

Signet 是一个自托管的开放核心平台，将身份认证、API 网关、结构化/非结构化数据、流程引擎与信任层抽成无界面的核心（Keycloak、APISIX、Hasura、PostgreSQL、Flowable 等），其上运行的第一个应用是符合越南第 30/2020/NĐ-CP 号议定的电子办公系统，覆盖收文、发文、登记、审批流程、督办与归档。平台按 H-P-D-I 四空间组织界面，支持一条命令安装附加应用；内置本地运行的 AI 助手（表单建议、问答、任务建议、隐私遮蔽），四个功能均可在无语言模型条件下运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无界面核心 + 电子办公应用的三层架构，一条命令安装附加应用（moc app install）
- 信任机制：SSO 身份、ClamAV 病毒扫描、哈希链审计台账、二维码/SHA-256 验证门户
- 本地 AI 助手四类任务，默认数据不出组织服务器，且无需语言模型也可运行
- 支持本地 Ollama（Qwen3 1.7B CPU）与可选的 OpenAI 兼容外部 API

## 适用场景

- 学校、机关小单位按议定 30/2020 管理公文收发与审批流程
- 组织希望数据自主可控地自建办公与集成底座
- 在扫描件上自动识别并建议登记字段
- 在本地文档库内进行带出处的自然语言问答

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L38: Signet tách phần dùng chung đó thành một **lõi chạy ngầm, không giao diện**, lắp hoàn toàn từ phần mềm nguồn mở để 
> L144: (Ollama, Qwen3 1,7B, chạy trên CPU) viết trích yếu và câu trả lời: `make ai-model` rồi `make up-ai`. Riêng bước vi

## 星数曲线

```mermaid
xychart-beta
    title "HIT-Champion/Signet 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 19 --> 40
    line [20, 38, 39, 39]
```

2026-11-12 20 → 2026-12-11 39（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 low · 依据 README sha `63e4af622f4d` · [字段定义](../../DATASET.md)*
