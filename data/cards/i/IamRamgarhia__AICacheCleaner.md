# IamRamgarhia/AICacheCleaner

⭐ 12 · TypeScript · NOASSERTION · 推送 2026-09-26 · [GitHub](https://github.com/IamRamgarhia/AICacheCleaner) · [官网](https://iamramgarhia.github.io/AICacheCleaner/) · 个人维护

**面向 Windows 用户的 AI 工具缓存清理与磁盘回收应用**

开源便携版 Windows 桌面应用，扫描各驱动器上 Claude Desktop、Cursor、Ollama、HuggingFace、PyTorch 等 AI 工具产生的缓存、模型权重与日志，按安全等级（可重建/需审查/受保护）分类后一键清理，清理前自动写入记录并软删除至回收站以支持一键还原。另提供按项目导出 AI 聊天记录、npm/pip 等包管理器缓存清理、Docker/WSL 磁盘空间分析与重复模型检测。macOS 版本尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 按 GREEN/YELLOW/RED 三级安全分类缓存并生成还原点
- 按项目导出源代码与相关 AI 对话记录为 zip
- 自动发现未知 AI 工具目录的厂商签名匹配
- 检测 Ollama/LM Studio/HuggingFace 中重复存储的模型

## 适用场景

- 清理 Claude Desktop、Cursor 等工具累积的缓存释放磁盘空间
- 换新电脑时按项目迁移 AI 聊天记录与代码
- 分析 Docker 虚拟磁盘与 WSL 发行版的空间占用
- 在删除前审查并保留 AI 工具的会话数据

## 场景标签

 · 领域:系统工具/磁盘清理

## 证据(README 行号)

> L36: **AICacheCleaner** is a free, open-source desktop app that helps you **clean Claude Desktop cache, clear Cursor cac
> L40: AICacheCleaner scans every drive, classifies each cache by safety (🟢 100% Safe / 🟡 Review / 🔴 Protected), and lets 
> L7: Platform: Windows

## 星数曲线

```mermaid
xychart-beta
    title "IamRamgarhia/AICacheCleaner 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-17", "2026-12-26"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-10 10 → 2026-12-26 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `f8320ac9da12` · [字段定义](../../DATASET.md)*
