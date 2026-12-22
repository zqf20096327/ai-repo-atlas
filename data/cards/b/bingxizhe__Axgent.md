# bingxizhe/Axgent

⭐ 4 · C++ · MIT · 推送 2026-11-11 · [GitHub](https://github.com/bingxizhe/Axgent) · 个人维护 · 中文 README

**Android 手机上的 GUI Agent：自然语言下达任务自动操作屏幕**

运行在 Android 设备上的通用 GUI Agent 应用：接收自然语言任务后自行规划，通过控件树、截图与 OCR 理解屏幕并执行点击、滑动、输入等操作。权限采用无障碍→Shizuku→Root 三级降级，支持后台虚拟屏与并行子 Agent、SKILL.md 技能加载、多服务商模型配置与上下文自动压缩。执行引擎基于 AutoX.js 定制分支（Rhino/ES5），默认对话与视觉模型分开配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级权限分级（无障碍→Shizuku→Root）与工具层硬拦截
- 58 个候选工具按模式与能力开关动态裁剪
- 后台虚拟屏运行其他应用，支持并行子 Agent
- SKILL.md 渐进式技能加载，支持 ZIP 导入导出

## 适用场景

- 用自然语言让手机自动完成填表、点按等界面操作
- 在后台虚拟屏并行执行多个自动化任务
- 在受限权限环境下按需降级使用 Shizuku/Root 能力

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: 在 Android 手机上运行的通用 GUI Agent：用自然语言下达任务，Agent 自己看屏幕、点按滑动、填表、读写文件。
> L14: - **自然语言任务**：直接描述目标，Agent 自行规划、观察、操作并给出结果
> L17: - **三级权限**：无障碍 → Shizuku → Root 逐级降级；全局与 Agent 双层开关，工具层硬拦截

## 星数曲线

```mermaid
xychart-beta
    title "bingxizhe/Axgent 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-18", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a9e558219e19` · [字段定义](../../DATASET.md)*
