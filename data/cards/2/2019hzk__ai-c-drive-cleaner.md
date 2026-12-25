# 2019hzk/ai-c-drive-cleaner

⭐ 6 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/2019hzk/ai-c-drive-cleaner) · 个人维护 · 中文 README

**Windows C 盘清理与无损搬家工具，AI 仅辅助决策**

基于 Rust + Tauri v2 的 Windows C 盘清理与 NTFS 联接点无损迁移桌面工具，功能覆盖 19 条内置规则的系统/浏览器/开发者缓存清理、微信/QQ/钉钉专项清理、SHA-256 重复文件查重与多线程空间分析。AI 决策助手为可选开关：不上传文件内容，仅上传脱敏路径统计，经强制 Function Calling 与重试输出诊断建议；Rust SafetyGuard 在代码层对系统目录一票否决，默认移入回收站。未配置 API 密钥时全部清理功能离线可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 决策助手可切本地 Ollama 离线使用，仅上传脱敏路径统计
- NTFS Junction 联接点无损搬家，失败自动回滚并支持一键还原
- Rust SafetyGuard 代码层拦截系统目录与自定义白名单
- 支持仅模拟试跑/回收站/彻底删除三档清理模式

## 适用场景

- 清理 C 盘的开发者与 AI 模型缓存（Hugging Face、Ollama、npm 等）
- 把微信/QQ 聊天媒体迁移到 D/E 盘而不丢聊天记录
- 对陌生的第三方大目录做用途鉴定与风险评分后再清理

## 场景标签

 · 领域:系统工具/磁盘管理

## 证据(README 行号)

> L29: ### 1. AI 决策助手（可选开启 · 支持云端双模型与本地 Ollama 离线免费）
> L30: 不配置任何 API 密钥时，所有本地清理、微信/QQ 专清、无损搬家、查重与空间分析功能 **100% 离线可用**；开启 AI 后解锁三大智能能力：
> L45: ### 4. C 盘目录无损搬家（NTFS 联接点迁移 + 一键还原）

## 星数曲线

```mermaid
xychart-beta
    title "2019hzk/ai-c-drive-cleaner 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-25"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-12-12 3 → 2026-12-25 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `f5989652da2e` · [字段定义](../../DATASET.md)*
