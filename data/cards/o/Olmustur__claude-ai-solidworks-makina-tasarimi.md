# Olmustur/claude-ai-solidworks-makina-tasarimi

⭐ 4 · 推送 2026-12-24 · [GitHub](https://github.com/Olmustur/claude-ai-solidworks-makina-tasarimi) · 个人维护

**用 Claude 与 SolidWorks 生成的灌装机 3D 设计模型集**

这是一组设计成果文件而非软件：作者通过 Claude 调用 SolidWorks COM API 生成脚本，完成一台 7200 瓶/小时设计目标的回转式灌装与封盖机，包含 313 个制造零件与 28 个装配体的 SolidWorks 2024 文件，按 9 个分组文件夹组织，附物料清单 Excel、爆炸图与 Blender 渲染动画。作者声明独立审计发现并修正了 8 处关键错误；模型为试验性设计，不具备制造条件，需 SolidWorks 2024 或更新版本打开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 313 个制造零件、28 个装配体的 SolidWorks 2024 文件，按 9 个分组组织
- 3B 模型由 Claude 通过 SolidWorks COM API 脚本生成
- 独立审计发现并修正 8 处关键装配错误
- 附物料清单 xlsx 与 Blender 生成的可视化素材

## 适用场景

- 查看用 AI 辅助生成的完整机械装配模型结构
- 以 SolidWorks 2024 打开并手动旋转检查各组件
- 参考回转式灌装封盖机的设计文档与物料清单

## 场景标签

 · 领域:机械工程/CAD 设计资料

## 证据(README 行号)

> L7: Saatte 7200 şişe hedefiyle tasarlanmış, sürekli döner bir makina. 24 dolum istasyonu ve 8 kapatma başlığı var. Bütün
> L13: 3B modelleri yapay zekâ asistanı Claude, SolidWorks'ün programlama arayüzü (COM API) üzerinden betiklerle yaptı. İs

## 星数曲线

```mermaid
xychart-beta
    title "Olmustur/claude-ai-solidworks-makina-tasarimi 星数(近 3 点)"
    x-axis ["2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-28 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `750c55be6882` · [字段定义](../../DATASET.md)*
