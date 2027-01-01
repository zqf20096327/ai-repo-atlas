# jlian/wingdex

⭐ 11 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/jlian/wingdex) · [官网](https://wingdex.app) · 个人维护

**拍鸟人群的照片识别与观鸟生涯清单应用**

面向“先拍照后识别”的观鸟者：批量上传照片后按时间与 GPS 聚类为 outings，在设备端完成物种识别（覆盖约 11,000 个 eBird 物种，按拍摄地点与季节先验重排），确认后积累个人生涯清单，支持 eBird Record Format 导入导出。识别模型为 39M 参数的 WingCLIP-0.3（从 BioCLIP-2 蒸馏），浏览器经 ONNX Runtime Web、iOS 经 Core ML 运行，照片不离开设备。部署依赖 Node 24+ 与 Cloudflare Workers/D1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端上物种识别：约 11,000 物种，按地点与月份先验重排，留出集 top-1 为 95.0%
- 照片不上传；一次性下载约 53 MB 模型后可离线识别
- 批量照片按时间/GPS 聚类、按哈希去重并合并会话
- eBird Record Format 检查单/生涯清单导入导出

## 适用场景

- 整理一天拍的鸟照并批量确认物种
- 积累并检索个人观鸟生涯清单
- 与 eBird 检查单互导同步

## 场景标签

`目标检测` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L11: WingDex is for **reverse birding**: people who take photos first and identify species later. Instead of checklists 
> L19: - **On-device species ID** - ~11,000 eBird species, reranked by where and when the photo was taken
> L54: WingCLIP-0.3 is a 39M-parameter image encoder distilled from BioCLIP-2 via WingCLIP-0.1. Small enough to download o

## 星数曲线

```mermaid
xychart-beta
    title "jlian/wingdex 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-26 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2534a55d7eae` · [字段定义](../../DATASET.md)*
