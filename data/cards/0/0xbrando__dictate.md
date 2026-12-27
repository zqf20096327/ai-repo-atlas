# 0xbrando/dictate

⭐ 20 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/0xbrando/dictate) · 个人维护

**Apple Silicon Mac 本地语音输入：按键说话转文字粘贴**

macOS 菜单栏语音听写工具：按住快捷键说话，松开后将转写文本粘贴到任意应用。语音识别（Parakeet v3 on MLX、Whisper）与可选的 LLM 文本清理（Fast/Balanced/Quality 档、Bullet Points/Professional 等写作风格、翻译）均在本地运行，无需账号或 API key；模型从 Hugging Face 下载。短句（≤8 词且格式合格）跳过编辑模型。支持 Universal Clipboard 跨设备粘贴、输入语言自动检测、个人词典与最近 10 条记录。需 Apple Silicon M1+、约 10 GB 磁盘空间；独立 Mac 应用仍在开发中，当前经 Python 或 Homebrew 以终端方式安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按住按键说话，松开后本地转写并粘贴到任意应用
- 本地 LLM 清理：大小写/标点修正、要点列表、翻译、写作风格
- 短句自动跳过编辑模型以降低延迟（识别中位 40 ms、Balanced 清理 228 ms）
- 菜单栏驻留，含输入设备、快捷键、声音与开机自启设置

## 适用场景

- 在任意 Mac 应用中用语音替代键盘输入
- 把口述内容整理成要点列表或正式文风
- 说英文、输出西班牙语等跨语言听写
- 两台 Mac 间通过 Universal Clipboard 粘贴口述文本

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Click where you’d normally type. Hold Left Control , speak, then let go. Dictate pastes your words right there.
> L29: Your speech engine always goes first. In **Clean Up**, Dictate checks transcripts of up to eight words for capitali

## 星数曲线

```mermaid
xychart-beta
    title "0xbrando/dictate 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-28 20 → 2026-12-27 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1040d9e0f071` · [字段定义](../../DATASET.md)*
