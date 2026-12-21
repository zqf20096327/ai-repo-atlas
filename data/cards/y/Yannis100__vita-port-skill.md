# Yannis100/vita-port-skill

⭐ 28 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Yannis100/vita-port-skill) · [官网](https://skills.sh/Yannis100/vita-port-skill) · 个人维护

**面向 agent 的 PS Vita 游戏移植技能包（VitaSDK/vitaGL 等）**

发布两个供 AI agent 加载的技能：vita-port 覆盖将游戏移植到 PS Vita 的六条路径（原生 VitaSDK、vitaGL、API 仿真、Android .so 加载、Java/TeaVM、静态重编译），vita-app-port 面向 Android 应用与非游戏工具移植。内容包含工具链与 CMake 配置、内存预算与线程放置、着色器转换、输入映射、VPK 打包校验、崩溃调试与性能剖析，并支持在真机上自动化构建-部署-测量循环。通过 npx skills add 安装，可指定目标 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六条移植路径的可行性分级与工具链配置指引
- 覆盖着色器转换、输入映射、LiveArea 打包与 VPK 校验
- 崩溃调试（Vita3K/vitacompanion）与性能剖析方法
- 支持在真机上自动执行构建→部署→测量→修复循环

## 适用场景

- 让 agent 协助把游戏移植为 PS Vita VPK homebrew
- 为 agent 配置 VitaSDK/vitaGL 工具链相关知识
- 在真机上自动迭代构建与性能测量流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Agent skills for porting software to the Sony PS Vita (PSVita / PS TV) as VPK homebrew.
> L9: - **vita-port** — porting games to the PS Vita (VitaSDK, vitaGL, Android .so loader, static

## 星数曲线

```mermaid
xychart-beta
    title "Yannis100/vita-port-skill 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-21"]
    y-axis "stars" 23 --> 29
    line [24, 25, 26, 27, 28, 28]
```

2026-11-22 24 → 2026-12-21 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a62d7de06329` · [字段定义](../../DATASET.md)*
