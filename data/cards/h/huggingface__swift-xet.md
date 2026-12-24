# huggingface/swift-xet

⭐ 32 · Swift · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/huggingface/swift-xet) · 组织维护

**Swift 版 Xet 协议库：从 HF 内容寻址存储下载文件**

Xet 协议的 Swift 实现，面向从 Hugging Face Hub 下载使用 Xet 存储的仓库文件：通过内容定义分块、去重与压缩实现高效传输。库实现下载路径，包含令牌刷新、重构查询、分块下载、LZ4/BG4+LZ4 解压与重组五个步骤；支持下载进度回调、按字节范围的部分下载、HTTP 连接池与超时配置、针对 408/429/5xx 等错误的自动重试。需 Swift 6.1+，通过 Swift Package Manager 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 Xet 协议下载路径：令牌刷新→重构查询→分块下载→解压→重组
- 支持进度回调与 byteRange 部分下载
- 可配置 HTTP 连接池、超时与重试策略（默认最多 5 次退避重试）
- 磁盘下载按最终偏移写入并原子重命名，内存占用与文件大小解耦

## 适用场景

- 在 Swift/iOS 应用中从 Hugging Face Hub 下载模型或数据集文件
- 只需下载文件部分字节范围（如大文件分段拉取）
- 需要可控吞吐、内存与连接数的自定义下载配置

## 场景标签

 · 领域:开发者工具/存储与传输

## 证据(README 行号)

> L5: for downloading files from Hugging Face's content-addressable storage (CAS).
> L9: This package implements the download path,
> L10: enabling Swift applications to fetch files from Hugging Face Hub repositories

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/swift-xet 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-25 32 → 2026-12-24 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `505adb848551` · [字段定义](../../DATASET.md)*
