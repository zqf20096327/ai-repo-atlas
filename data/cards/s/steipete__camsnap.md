# steipete/camsnap

⭐ 155 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/steipete/camsnap) · [官网](https://camsnap.ai) · 个人维护

**面向开发者的终端 RTSP/ONVIF 摄像头快照、剪辑与移动检测 CLI**

camsnap 是一个终端 CLI 工具，从网络摄像头抓取快照与短片，并在画面变化时执行用户指定的 shell 命令。它通过 ONVIF 发现局域网内的摄像头，经 RTSP/RTSPS 采集画面，macOS/Linux 上也支持本地摄像头（AVFoundation/v4l2）。提供 add/list/snap/clip/watch/discover/ptz/sweep/doctor 等子命令；移动检测基于 ffmpeg 场景变化检测并带阈值与冷却机制，动作命令可注入摄像头名、分数、时间等环境变量。配置以明文凭证存于用户目录 YAML。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONVIF 网络发现 + RTSP/RTSPS 采集，支持自定义 transport/stream/client
- watch 基于 ffmpeg 场景变化检测，支持 --threshold/--cooldown/--json 与环境变量注入的异步动作
- 本地摄像头支持快照、剪辑与 PTZ 控制（pan/tilt/zoom），macOS 的 sweep 可沿云台弧线批量采集帧并输出 manifest.json
- doctor 命令分类诊断认证、网络、本地设备与 macOS 相机权限故障

## 适用场景

- 在终端为网络摄像头定时抓帧或录制短片
- 摄像头画面出现移动时自动触发自定义脚本（如通知/记录）
- 扫描局域网内的 ONVIF 设备并诊断连通性问题
- 控制 USB 云台摄像头并沿 pan 弧线采集带位置记录的帧序列

## 场景标签

 · 领域:物联网/视频监控工具

## 证据(README 行号)

> L9: **camsnap** takes snapshots and short clips from your network cameras, and runs a command of your choice when someth
> L56: |`watch`|Detect scene changes and run a shell action.|
> L83: `watch` uses ffmpeg scene-change detection and applies a cooldown between actions. Set `--threshold` to a finite nu

## 星数曲线

```mermaid
xychart-beta
    title "steipete/camsnap 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 149 --> 156
    line [150, 151, 153, 154, 153, 154, 155, 155]
```

2026-11-26 150 → 2026-12-25 155（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `25bdd7051e23` · [字段定义](../../DATASET.md)*
