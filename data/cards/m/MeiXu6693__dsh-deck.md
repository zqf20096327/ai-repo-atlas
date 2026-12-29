# MeiXu6693/dsh-deck

⭐ 4 · Kotlin · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/MeiXu6693/dsh-deck) · 个人维护 · 中文 README

**在 Android 手机沙箱中运行 DeepSeek agent 并操控应用的宿主**

DSH Deck 是一个 Android 应用，在手机的 Linux 沙箱中运行 DeepSeek Harness agent，无需电脑、Root 或操控权限。AI 可在虚拟副屏小窗中操作指定应用并随时交还控制权；可按文件夹粒度把手机目录接入沙箱，供 Python 脚本处理表格与图片；支持 arm64 设备上经无障碍服务用音量键熄屏让长任务继续运行。修改作用于手机原件，数据会发送到模型服务。提供 APK 下载，遵循 AGPL-3.0-only，基于 Mika 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Linux 沙箱内运行 DeepSeek Harness，无需电脑/Root
- 虚拟副屏小窗中 AI 操作应用，可人工接管后交还
- 按文件夹粒度授权手机目录接入沙箱
- 音量键熄屏下长任务继续运行（无障碍服务）

## 适用场景

- 主屏使用手机的同时让 AI 在副屏代为操作应用查路线、下单
- 每周批量汇总报名表 CSV，自动排序并标出重复项
- 熄屏后让脚本类长任务继续执行，亮屏查看进度

## 场景标签

`GUI 自动化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **AI 在副屏操作应用，主屏留给你。展开小窗，就能接手。**
> L7: Deck 在 Android 手机上的 **Linux 沙箱**里运行 DeepSeek Harness。在工作区跑脚本、处理文件，无需电脑、Root 或手机操控权限。你可以单独接入一个手机文件夹，也可以授权 AI 操作指定应用。

## 星数曲线

```mermaid
xychart-beta
    title "MeiXu6693/dsh-deck 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-27 3 → 2026-12-29 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2b74dc26e7f3` · [字段定义](../../DATASET.md)*
