# mezentsevs/typing-trainer

⭐ 35 · PHP · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mezentsevs/typing-trainer) · 个人维护

**全栈 SPA 触屏打字训练器，支持 AI 生成练习文本**

面向触屏打字练习者的全栈 SPA 训练器，用 PHP/Laravel/MySQL 与 Vue 构建并自托管部署。按语言和数量生成随机课程；结业测试文本来自三种策略：基于体裁的 AI 生成（云端或本地模型）、预置数据库样本或用户上传文件，策略间以策略模式切换。提供虚拟键盘、逐字符错误高亮、WPM/错误数/用时统计与进度追踪，支持多语言布局和注册登录。安装依赖 Docker（Laravel Sail）与 npm 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三种结业测试文本来源：AI（云/本地模型）、种子数据库、用户上传文件
- 虚拟键盘多布局支持，含修饰键与手区区分提示
- 实时 WPM、错误数、用时与完成度追踪
- 自适应课程生成，按用户进度调整长度与难度

## 适用场景

- 自托管打字训练站，从零练习触屏打字
- 用本地模型（如 LM Studio）生成体裁化练习文本
- 多语言键盘布局的肌肉记忆训练与错键统计

## 场景标签

 · 领域:教育/输入工具

## 证据(README 行号)

> L13: A full-stack SPA typing trainer for mastering touch-typing. It generates random lessons based on language and count
> L43: ### AI-Powered Content & Extensible Text Generation Strategies
> L88: - Run Docker Desktop (with wsl - for Windows only)

## 星数曲线

```mermaid
xychart-beta
    title "mezentsevs/typing-trainer 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 30 --> 36
    line [31, 32, 33, 34, 35, 35]
```

2026-11-25 31 → 2026-12-24 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3c619bf85c3e` · [字段定义](../../DATASET.md)*
