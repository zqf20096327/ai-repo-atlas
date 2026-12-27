# huchukato/stemify-audio-splitter

⭐ 26 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/huchukato/stemify-audio-splitter) · [官网](https://huchukato.dev/) · 个人维护

**音乐人/开发者用 AI 将歌曲分离成人声鼓贝斯等音轨**

基于 Facebook Research Demucs v4 (htdemucs) 的音频分离工具，将 MP3（≤20 MB）拆分为 vocals、drums、bass、instrumental 四条音轨，并自动分析 BPM 与调性写入文件名。提供 Electron 桌面应用（macOS/Windows/Linux 安装包，内置 PyInstaller 打包的 Python 后端）与自托管 Web 应用（Flask + React）两种形态；支持 Apple Silicon 上 Metal (MPS) GPU 加速并自动回退 CPU，附带历史分离库、波形播放器、ZIP 一键下载，以及通过 AbletonMCP 让 AI 助手（Claude Desktop 等）加载音轨到 Ableton Live。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Demucs v4 四轨分离，文件名自动嵌入 BPM 与调性（librosa 分析）
- 桌面安装包与自托管 Web 双形态，后端随应用打包免配置
- Apple Silicon Metal (MPS) 加速并自动 CPU 回退
- AbletonMCP 集成，AI 助手可控制 Ableton 加载分离音轨

## 适用场景

- 把歌曲拆成人声/鼓/贝斯轨用于翻唱或混音练习
- 为 Ableton 制作流程批量准备分离音轨
- 自托管 Web 服务处理音频分离任务

## 场景标签

 · 领域:音频处理/音乐工具

## 证据(README 行号)

> L12: Split any song into **vocals, drums, bass and instrumental** with AI — available as a **desktop app** (macOS, Windo
> L17: - 🎚️ **AI stem separation** — Facebook Research Demucs v4 (htdemucs)

## 星数曲线

```mermaid
xychart-beta
    title "huchukato/stemify-audio-splitter 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-12", "2026-12-22", "2026-12-27"]
    y-axis "stars" 21 --> 27
    line [22, 23, 25, 26, 26]
```

2026-11-28 22 → 2026-12-27 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `05fd47be36ba` · [字段定义](../../DATASET.md)*
