# huggingface/swift-xet

⭐ 32 · Swift · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/huggingface/swift-xet) · 组织维护

**Swift 应用从 Hugging Face Hub Xet 存储下载文件的协议实现**

Xet 协议的 Swift 实现，实现下载路径：从 Hugging Face 的内容寻址存储（CAS）拉取文件，依托内容定义分块、去重与压缩进行传输。工作流程为获取 Hub 短期 CAS 令牌、查询重构元数据、从 xorb 存储取分块、LZ4/BG4+LZ4 解压并按序重组。支持整文件与按字节范围的部分下载、进度回调（100ms 节流）、磁盘临时文件原子重命名、网络错误与特定状态码的自动重试及 HTTP 连接池/超时配置。要求 Swift 6.1+/Xcode 16.3+，仅覆盖下载，不含上传。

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

- 内容定义分块、去重与压缩的文件下载
- byteRange 部分下载与进度回调（最多每 100ms 更新一次）
- 网络错误/408/429/5xx 自动重试，最多 5 次指数退避
- 磁盘下载按最终偏移写入分块，内存占用有界

## 适用场景

- 在 Swift/iOS 应用中从 Hugging Face Hub 仓库下载模型或数据集文件
- 下载大文件时按字节范围只取所需片段
- 弱网环境下依赖自动重试保证下载完成

## 场景标签

 · 领域:开发工具/数据传输基础设施

## 证据(README 行号)

> L5: for downloading files from Hugging Face's content-addressable storage (CAS).
> L9: This package implements the download path,
> L10: enabling Swift applications to fetch files from Hugging Face Hub repositories

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/swift-xet 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-03 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b6a322c2757f` · [字段定义](../../DATASET.md)*
