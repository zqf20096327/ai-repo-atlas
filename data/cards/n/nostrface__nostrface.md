# nostrface/nostrface

⭐ 66 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/nostrface/nostrface) · [官网](https://nostrface.co) · 组织维护

**去中心化开放权重模型与数据集的发布、发现与 BT 分发层**

基于 Nostr 的开放权重模型/数据集发现与协调层：通过签名的 NIP-35 kind-2003 事件发布经校验的磁力链接，文件传输由内置引擎执行 BEP-52 混合 v1+v2 种子（trackers+DHT），并以 BEP-19/flat web seeds（如钉定 Hugging Face revision）兜底。客户端逐文件做 SHA-256 校验，Swarm 健康度依赖 Web-of-Trust 签名的 scrape 事件，无中心索引与遥测。提供 CLI、本地 Web UI、Docker 镜像与自托管 relay。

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

- 签名 NIP-35 (kind 2003) 事件发布模型与数据集磁力链
- BEP-52 混合 v1+v2 种子，下载逐文件 SHA-256 校验
- 模型与数据集为一等公民，支持 HF revision 钉定导入
- CLI 每条命令输出 JSON，附带本地 Web UI 与 Docker seeder

## 适用场景

- 无中心索引地发布/发现开源模型权重与数据集
- 为濒危模型做自动补种（autopilot seeder）
- 将本地目录或 Hugging Face 仓库一键签名发布到 Nostr
- 自托管 relay 运行去中心化模型分发网络

## 场景标签

 · 领域:AI 基础设施/去中心化分发

## 证据(README 行号)

> L17: A **Nostr-native, censorship-resistant discovery and coordination layer for
> L19: signed NIP-35 (kind 2003) events; actual file transfer is BitTorrent —

## 星数曲线

```mermaid
xychart-beta
    title "nostrface/nostrface 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 11 --> 71
    line [16, 39, 46, 55, 58, 60, 61, 63, 64, 66]
```

2026-12-14 16 → 2026-12-26 66（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `93799cd32105` · [字段定义](../../DATASET.md)*
