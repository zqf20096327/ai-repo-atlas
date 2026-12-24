# umutkeltek/healthsave-observatory

⭐ 117 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/umutkeltek/healthsave-observatory) · [官网](https://healthsave.app/for/self-hosters/?utm_source=github-observatory) · 个人维护

**自托管健康数据观测台：聚合 Apple Health 等数据入自有数据库**

为 HealthSave iPhone 应用提供配套的自托管仪表盘：通过 iPhone 应用、早期可穿戴插件、Garmin/Samsung 文件导入等渠道把睡眠、活动、血液检测等读数汇入本机 TimescaleDB，每条读数与个人基线对比计算趋势、离群值与恢复分，使用普通统计方法，README 声明计算无需 AI 模型。数据经签名 webhook/API 入站，默认拒绝出站；输出包括 Web 仪表盘、Grafana、Home Assistant/MQTT、只读 API、CSV/JSON 导出及可选的每周简报（本地 Ollama 摘要，云端模型需显式开启且只接收派生结论）。运行需 Docker Compose v2，镜像支持 amd64/arm64，另有付费备份服务 Observatory Care 与应用内一次性购买的全量同步功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多源数据入站：Apple Health、Whoop/Amazfit 插件、Garmin/Samsung/Huawei 文件导入、CSV/PDF 血检上传、23andMe/VCF 基因数据比对 ClinVar
- 所有读数与个人近期历史基线对比，每条结论展示数据与计算过程；多设备数据不合并、缺数据日显示为空缺
- 输出通道：只读 /api/v2、CSV/JSON 导出、Home Assistant/MQTT、Grafana、MCP 连接 Claude 客户端
- 本地优先与默认拒绝出站：原始读数留在自有数据库，云端模型仅在开启后接收去标识的派生结论

## 适用场景

- 在自有服务器/NAS 上集中保存 Apple Health 等可穿戴设备的长期读数
- 按个人基线查看睡眠、活动、血检的趋势与异常发现
- 通过 Home Assistant、Grafana 或私有 API 消费健康信号
- 用 MCP 让本地 Claude 客户端只读查询自己的健康记录

## 场景标签

 · 领域:健康/自托管数据平台

## 证据(README 行号)

> L36:  Your readings live in a database on your own machine: a laptop, a NAS, a mini PC or a home server. There is no Hea
> L149: - **A weekly brief, if you want one.** A local model (Ollama) can summarize findings that were already computed. A
> L155: The API stores every reading with the device it came from. The worker computes findings with plain statistics: tre

## 星数曲线

```mermaid
xychart-beta
    title "umutkeltek/healthsave-observatory 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 105 --> 118
    line [107, 106, 107, 108, 109, 111, 112, 111, 112, 113, 114, 115, 116, 117, 117]
```

2026-11-25 107 → 2026-12-24 117（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d60121120425` · [字段定义](../../DATASET.md)*
