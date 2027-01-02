# DrAlexLiu/OctoPrint-PiNozCam

⭐ 67 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/DrAlexLiu/OctoPrint-PiNozCam) · [官网](https://pinozcam.readthedocs.io/en/latest/) · 个人维护

**树莓派上本地运行 AI 检测 3D 打印失败的 OctoPrint 插件**

OctoPrint 插件：读取打印机摄像头画面，在本机运行目标检测模型识别打印失败，可在 Telegram/Discord 中报警、查看画面并远程暂停/停止打印，支持灵敏度调节与遮挡区域屏蔽。检测完全在本地执行，不上传帧画面；运行时自动选择 CPU/NPU/GPU 中最快的后端，无后端时回退 CPU。需 OctoPrint 与 Python 3.7+ 的 Linux 环境，明确不支持 Windows、Intel Mac 与安卓。README 提示其为监控辅助而非安全系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 AI 失败检测，帧不上传、无订阅费用
- 支持 CPU、NPU（Rockchip/Allwinner）、Jetson Orin、Vulkan GPU 与 Apple Neural Engine
- Telegram/Discord 集成实现报警与远程暂停/停止/查看
- 512 MB 内存设备（Pi Zero 2 W）即可运行

## 适用场景

- 打印时自动检测失败并暂停或停止打印
- 通过 Telegram/Discord 在手机上查看打印机状态与画面
- 低成本树莓派 5 上搭建本地打印监控

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L4:  AI failure detection + phone monitoring &amp; control for OctoPrint —
> L15: PiNozCam watches your OctoPrint camera, spots failures, and alerts you —
> L16: or pauses or stops the print for you. Detection runs on your own machine,

## 星数曲线

```mermaid
xychart-beta
    title "DrAlexLiu/OctoPrint-PiNozCam 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 66 --> 68
    line [67, 67]
```

2026-12-31 67 → 2027-01-02 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b85f28b02eb4` · [字段定义](../../DATASET.md)*
