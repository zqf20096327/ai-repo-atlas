# martrtr/rintawa

⭐ 43 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/martrtr/rintawa) · 个人维护

**给叙事世界构建者的本地优先持久世界运行时引擎**

Rintawa 是一个本地优先的运行时，用于运行由不可变 RTW 包组装而成的持久世界（World）。Core 负责包执行、所有者作用域权限、有界扩展传输与原子化 SQLite 世界存储；角色、对话与 AI 体验由兼容的 rtwKit 扩展包提供，全新构建不含预配置图形界面。支持 Windows 安装包、Linux 安装脚本、Android APK 安装，并可从源码用 Cargo 构建。项目处于早期开发阶段，完整 0.0.1 体验尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 四表 SQLite 持久世界状态与原子变更集
- 沙箱 WASM 扩展执行与显式能力权限管理
- RTW 包内容寻址安装与可移植世界模板
- Windows/Linux/Android 多平台安装与桌面 launcher

## 适用场景

- 搭建有状态的交互式叙事世界并管理扩展权限
- 在本地运行角色扮演/对话类扩展包内容
- 为叙事应用开发沙箱化的 WASM 扩展

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Rintawa is a local-first runtime for persistent Worlds assembled from immutable
> L33: the end-to-end character, Chat and AI experience is supplied by compatible

## 星数曲线

```mermaid
xychart-beta
    title "martrtr/rintawa 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-14", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 45
    line [22, 23, 24, 23, 32, 35, 37, 41, 42, 43, 43]
```

2026-12-04 22 → 2027-01-02 43（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `f21435b2211d` · [字段定义](../../DATASET.md)*
