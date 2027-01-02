# Xmax-AI/XmaxSDK-Windows

⭐ 34 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Xmax-AI/XmaxSDK-Windows) · [官网](https://platform.xmax.ai/docs) · 组织维护 · 中文 README

**面向 Windows 开发者的实时交互式视频生成 SDK**

XmaxSDK 提供 Windows 平台的 C++/C# 接口，接入 Xmax 托管模型，实现媒体采集、视频流、逐帧生成与本机渲染的端到端管线，延迟为数百毫秒级，输出最高 1080p。官方给出角色替换、虚拟换装、视频风格化、AI 伴侣四类用例与演示视频。安装通过 NuGet 包或 GitHub Releases 下载后以 CMake 链接；运行需 Xmax API key，实时通信依赖 Agora RTC SDK，媒体上传下载依赖腾讯云 COS 集成。使用需遵守肖像与声音的授权要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端管线：媒体采集、视频流、逐帧生成、本机渲染
- 四类实时用例：角色替换、虚拟换装、视频风格化、AI 伴侣
- NuGet（WinUI/WPF）与 CMake（C++）两种接入方式
- 延迟数百毫秒级，支持最高 1080p 实时生成

## 适用场景

- 在直播或摄像头画面中把人物实时替换为指定角色
- 视频换装或按参考图改变视频风格
- 在摄像头画面中加入可手势交互的虚拟角色

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L9: We introduce XmaxSDK, a Windows SDK designed for real-time interactive video generation via Xmax models. XmaxSDK imp
> L94: - An Xmax API key

## 星数曲线

```mermaid
xychart-beta
    title "Xmax-AI/XmaxSDK-Windows 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-12", "2026-11-19", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 23
    line [3, 4, 5, 16, 22, 22]
```

2026-11-02 3 → 2027-01-02 22（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `01f7b28c34de` · [字段定义](../../DATASET.md)*
