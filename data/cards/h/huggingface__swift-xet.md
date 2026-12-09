# huggingface/swift-xet

⭐ 32 · Swift · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/huggingface/swift-xet) · 组织维护

**为 Swift 应用从 HF Xet 存储下载文件的协议实现库**

Xet 协议的 Swift 实现，实现下载路径：通过 Hub 获取短期 CAS 访问令牌，查询文件块元数据，从 xorb 存储拉取压缩块，用 LZ4 或 BG4+LZ4 解压并按序重组文件。支持按字节区间部分下载、进度回调、HTTP 客户端池与超时配置、以及针对网络错误和特定状态码的自动重试（默认最多 5 次，xorb 断点续传）。以 Swift Package 形式提供，要求 Swift 6.0+/Xcode 16+，支持 Apple 多平台与 Linux。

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

- 内容定义分块、去重与压缩的高效文件传输下载路径
- 支持 byteRange 部分下载与进度回调（磁盘下载内存占用受网络缓冲限制）
- 自动重试机制，xorb 下载断点续传，403 时换取新预签名 URL
- Swift 原生实现，替代 Rust FFI 桥接方案

## 适用场景

- 在 Swift/iOS 应用中从 Hugging Face Hub 仓库下载模型或数据集文件
- 只需下载大文件指定区间的场景
- 需要进度反馈与网络不稳定环境自动重试的下载任务

## 场景标签

 · 领域:开发工具/文件传输

## 证据(README 行号)

> L3: A Swift implementation of the
> L9: This package implements the download path,
> L10: enabling Swift applications to fetch files from Hugging Face Hub repositories

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/swift-xet 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-10 32 → 2026-12-09 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0f81f38e2938` · [字段定义](../../DATASET.md)*
