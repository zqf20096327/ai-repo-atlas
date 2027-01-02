# Naiteiy/music-cover

⭐ 42 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Naiteiy/music-cover) · [官网](https://github.com/Naiteiy/music-cover/releases/latest) · 个人维护 · 中文 README

**给音乐爱好者的本地 AI 翻唱工作台：分离、换声、混音、导出**

基于 Electron + Vue 的本地优先桌面应用，集成 UVR 人声/伴奏分离、去混响降噪、RVC 换声与音色训练/导入，配 Logic 风格混音台（10 段 EQ、±24 dB 增益）并导出 WAV/MP3；支持网易云 .ncm 解密与内嵌封面读取。全程本机处理，音频不上传云端，模型就绪后可离线使用。提供 macOS/Windows 安装包（约 132–154 MB）与源码运行方式；首次启动需安装运行环境并下载约 1.5 GB 模型；音质后处理为确定性 DSP 而非 AI 修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- UVR 分离（HQ3/Kim/Karaoke）+ RVC 换声、人声训练与自有模型导入
- 网易云 .ncm 自动解密，读取内嵌专辑封面
- 全程本地处理，无账号、无云上传、无遥测，可离线使用
- Logic 风格混音台：10 段 EQ、透亮度/干湿度、WAV/MP3 导出

## 适用场景

- 把一首歌换成指定音色制作 AI 翻唱
- 训练自己的音色模型并导入用于换声
- 分离人声/伴奏，或处理对唱合唱的分轨
- 制作完成后本地混音并导出成品音频

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L16: **MusicCover Studio** 是一个本地优先的 AI 翻唱桌面应用：上传一首歌，完成人声/伴奏分离、去混响降噪、RVC 换声（或训练自己的音色）、10 段 EQ 混音，最后导出 WAV / MP3。从导入到导出都在你
> L36: - **分离与清洗**：UVR 人声/伴奏分离（HQ3 / Kim / Karaoke 可选）→ 去混响 → 降噪；可选多人声分轨（对唱/合唱）。
> L37: - **RVC 换声**：选模型与保存点、试听、批量转换；可调变调、`rmvpe/fcpe`、`index_rate`、`protect`；支持**导入自己的 RVC 模型**与**人声训练**。

## 星数曲线

```mermaid
xychart-beta
    title "Naiteiy/music-cover 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 23 --> 43
    line [24, 42, 42]
```

2026-12-30 24 → 2027-01-02 42（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e70946e9272e` · [字段定义](../../DATASET.md)*
