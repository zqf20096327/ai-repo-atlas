# Naiteiy/music-cover

⭐ 42 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Naiteiy/music-cover) · [官网](https://github.com/Naiteiy/music-cover/releases/latest) · 个人维护 · 中文 README

**给翻唱爱好者的本地 AI 换声工作台：分离、RVC 换声、混音导出**

Electron 桌面应用，把 .ncm 解密、UVR 人声/伴奏分离、去混响降噪、多人声分轨、RVC 换声与人声训练、Logic 风格混音台与 WAV/MP3 导出收进一个工作流，分项目线与工具线两条主线。面向想用自己的音色制作翻唱歌曲的用户。运行环境与模型（约 1.5 GB）首次启动时下载，之后可离线；全程本地处理，无账号、无云上传、无遥测。macOS arm64 已实机验证，Windows/Intel Mac 为 CI 构建未实机验证，安装包未签名。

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

- ncm 解密 → UVR 分离 → 去混响 → RVC 换声 → 混音导出的完整本地流程
- RVC 支持模型选择、批量转换、导入自有模型与人声训练
- Logic 风格混音台：10 段 EQ、透亮度/干湿度、波形拖动
- 本地优先：无账号、无云上传，环境就绪后可离线使用

## 适用场景

- 把翻唱歌曲的人声换成自己训练的 RVC 音色
- 从网易云 ncm 文件提取并分离人声/伴奏
- 本地混音调 EQ 后导出 WAV/MP3 成品

## 场景标签

 · 领域:音乐/音频工具

## 证据(README 行号)

> L3: **本地 AI 翻唱工作台**：上传一首歌，完成人声/伴奏分离、去混响降噪，用 RVC 换成你的音色，再到 Logic 风格混音台对轨、导出。全程本机运行，**音频不上传云端**。
> L11: 把「`.ncm` 解密 → UVR 分离 → 去混响/降噪 → 多人声分轨 → RVC 换声/训练 → 混音导出」收进一个桌面应用，分成两条主线：
> L20: - **RVC 换声**：选模型与保存点、试听、批量转换；可调变调、`rmvpe/fcpe`、`index_rate`、`protect`；支持**导入自己的 RVC 模型**与**人声训练**。

## 星数曲线

```mermaid
xychart-beta
    title "Naiteiy/music-cover 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 23 --> 43
    line [24, 42]
```

2026-12-30 24 → 2026-12-31 42（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `972f79deff0a` · [字段定义](../../DATASET.md)*
