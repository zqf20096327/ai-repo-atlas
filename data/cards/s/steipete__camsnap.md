# steipete/camsnap

⭐ 155 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/steipete/camsnap) · [官网](https://camsnap.ai) · 个人维护

**管理 RTSP/ONVIF 摄像头抓拍、录像与移动侦测的 CLI 工具**

命令行工具，从 RTSP 摄像头抓取快照与短视频，发现局域网内 ONVIF 设备，并基于 ffmpeg 场景变化检测触发 shell 动作；支持 macOS/Linux 本地摄像头（AVFoundation/v4l2）与 PTZ 控制、pan 弧线扫拍，`doctor` 命令做连通性与认证诊断。配置存于 YAML 文件（明文保存凭据、用户权限）。经 Homebrew、GitHub Releases 二进制、容器或 Go 源码分发；Windows 仅支持网络摄像头。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RTSP 快照/短视频抓取与 ONVIF 设备发现
- watch 命令基于 ffmpeg 场景变化检测触发 shell 动作（阈值/冷却/JSON 事件输出）
- macOS/Linux 本地摄像头抓拍与 USB 摄像头 PTZ 控制，sweep 弧线扫拍生成 manifest
- doctor 命令分类诊断认证、网络与权限故障

## 适用场景

- 定时或按需从网络摄像头抓帧存档
- 检测到画面变化时执行自定义 shell 脚本
- 局域网内发现并检查 ONVIF 摄像头配置

## 场景标签

 · 领域:监控/视频采集工具

## 证据(README 行号)

> L9: camsnap is a command-line tool for capturing snapshots and short clips from RTSP cameras, discovering ONVIF devices,
> L77: `watch` uses ffmpeg scene-change detection and applies a cooldown between actions. Set `--threshold` to a finite nu

## 星数曲线

```mermaid
xychart-beta
    title "steipete/camsnap 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 149 --> 156
    line [150, 151, 153, 154, 153, 154, 155]
```

2026-11-25 150 → 2026-12-24 155（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `3f83345d7d5b` · [字段定义](../../DATASET.md)*
