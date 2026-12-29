# AshNodeInlet/deepfacelive

⭐ 20 · MIT · 推送 2026-12-27 · [GitHub](https://github.com/AshNodeInlet/deepfacelive) · 个人维护

**Windows 便携版实时人脸换脸运行包**

Deepfacelive 的便携式 Windows 打包发行：免安装、解压即用，配置文件与二进制同目录存放，多副本可并存互不干扰。支持本地 profile 存储、配置热重载、缓存目录通过环境变量重定向、扩展模块按 profile 启用以降低空闲内存，日志轮转与崩溃转储均保留本地。可选 GPU 后端通过 profile 开关启用，缺驱动时报软错误而非中断。提供 ZIP 下载并附 SHA-256 校验。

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

- 便携 x64 包免安装，配置随二进制存放，多副本并存
- 可选 GPU 后端由 profile 开关选择，缺驱动软失败
- 缓存与 profile 本地化，可用环境变量重定向缓存路径
- 扩展模块放入 extensions 目录并按 profile 启用

## 适用场景

- 在 Windows 10/11 上免安装运行实时换脸流程
- 多版本并存且各自保留独立配置与缓存
- 磁盘紧张的机器把工作缓存重定向到其他分区

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L107: `ai` · `onnx` · `windows` · `utility` · `insightface` · `x64` · `deepfacelive-portable` · `deepfacelive-setup` · `
> L7: > 🔧 **Portable Windows build** for clean installs, local profiles and side-by-side version folders.

## 星数曲线

```mermaid
xychart-beta
    title "AshNodeInlet/deepfacelive 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-28 20 → 2026-12-29 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `786d87a21e87` · [字段定义](../../DATASET.md)*
