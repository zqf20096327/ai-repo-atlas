# aignostics/python-sdk

⭐ 14 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/aignostics/python-sdk) · [官网](https://aignostics.readthedocs.io) · 组织维护

**数字病理分析平台 Aignostics 的 Python SDK**

访问 Aignostics Platform 的 Python SDK，含四个组成部分：Client Library（Python 代码集成）、CLI（命令行）、Launchpad（macOS/Windows/Linux 桌面应用）、示例笔记本（Jupyter/Marimo）。平台以云端服务运行计算病理学应用（如 HETA 肿瘤微环境分析），用户提交整片图像（WSI），平台执行基于机器学习的组织与细胞分析并输出 QuPath GeoJSON、TIFF、CSV 结果。使用需组织注册并签署商业协议，强制 2FA。SDK 已声明废弃，2027 年 4 月 30 日后归档，迁移至 REST API 或 Console。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类访问接口：桌面应用 Launchpad、CLI、Python 库、示例笔记本
- 单批最多提交 500 张 WSI，结果按切片增量交付
- 支持 pyramidal DICOM、TIFF、SVS 输入格式
- 结果 30 天后自动删除，可提前手动删除

## 适用场景

- 将 HETA 等病理分析应用集成进 Python 分析流程
- 批量处理数百张整片图像并获取定量测量结果
- 通过桌面应用在浏览器外的本地环境上传并监控分析

## 场景标签

 · 领域:数字病理/医学影像

## 证据(README 行号)

> L26: The **Aignostics Platform** runs computational pathology applications — such as HETA, which analyzes the tumor micr
> L85: 2. **Multiple Access Points:** Interact with the platform via various pathways, from **Aignostics Launchpad** (desk
> L5: > The Aignostics Python SDK is deprecated and gets only bug fixes and security fixes until April 30, 2027. After tha

## 星数曲线

```mermaid
xychart-beta
    title "aignostics/python-sdk 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `b457a6206020` · [字段定义](../../DATASET.md)*
