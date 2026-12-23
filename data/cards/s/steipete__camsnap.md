# steipete/camsnap

⭐ 154 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/steipete/camsnap) · [官网](https://camsnap.ai) · 个人维护

**给摄像头用户的 RTSP/ONVIF 抓拍与移动检测命令行工具**

Go 编写的命令行工具：从 RTSP 摄像头抓取快照与短视频、发现 ONVIF 设备、基于 ffmpeg 场景变化检测触发 shell 动作，并支持 macOS/Linux 本地网络摄像头（列设备、抓帧、PTZ 控制与弧形扫拍）。配置存于 YAML，含 doctor 诊断命令；macOS 14+/Linux/Windows/Docker 可用，Windows 不支持本地摄像头。主题标签含 ai 但 README 未描述任何模型推理功能。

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

- RTSP 快照/短片抓取与 ONVIF 设备发现
- watch 命令基于 ffmpeg 场景变化检测触发 shell 动作并输出 JSON 事件
- 本地摄像头支持 PTZ 控制与 macOS 弧形扫拍（sweep）
- doctor 命令分类诊断认证、网络与 macOS 相机权限故障

## 适用场景

- 定时或按需从 RTSP 摄像头抓取画面和短片
- 画面变化时自动执行自定义 shell 脚本
- 局域网内发现并诊断 ONVIF 摄像头
- 本地 USB 摄像头的抓帧与 PTZ 控制

## 场景标签

 · 领域:视频/监控工具

## 证据(README 行号)

> L9: camsnap is a command-line tool for capturing snapshots and short clips from RTSP cameras, discovering ONVIF devices,
> L77: `watch` uses ffmpeg scene-change detection and applies a cooldown between actions. Set `--threshold` to a finite nu

## 星数曲线

```mermaid
xychart-beta
    title "steipete/camsnap 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 149 --> 155
    line [150, 151, 153, 154, 153, 154, 154]
```

2026-11-24 150 → 2026-12-23 154（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `faff60b0f41f` · [字段定义](../../DATASET.md)*
