# Shizuku-Yume/Novelive

⭐ 4 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Shizuku-Yume/Novelive) · 个人维护 · 中文 README

**桌面应用：把小说改编成可玩的视觉小说**

Novelive 是基于 Electron 的桌面应用，提供两种模式：导入 TXT/EPUB/Markdown/DOCX/PDF 小说后，由 Novelive Agent 生成角色立绘、背景、CG、剧本与舞台指示，流程在两个检查点暂停供用户确认；也可离线打开共享的 .novelive 包直接阅读，无需 API key。改编后可在内置编辑器逐场景修改，按作品/卷/系列导出。模型接入由用户在设置中自行配置 provider 与 API key，密钥本地加密存储，用量视图按作品与阶段统计 token 与费用。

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

- Agent 全书改编流程：生成故事圣经、术语表与剧本，两个检查点人工确认
- 离线 .novelive 播放器：分层背景、立绘、CG、镜头移动与粒子效果
- 接入 OpenAI 兼容、OpenAI Responses 与 Anthropic provider，按角色分配模型
- 内置本地高清放大（Real-ESRGAN ncnn）与背景去除（U²-NetP ONNX）

## 适用场景

- 把喜欢的小说导入后生成可玩的视觉小说
- 离线阅读他人分享的 .novelive 故事包
- 在内置编辑器中修改剧本与插画后重新导出

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L25: When reading a favorite novel, it's easy to picture the characters standing right there, speaking their lines. Nove
> L29: - **Create**: Import a novel and let Novelive Agent build out character sprites, backgrounds, CGs, scripts, and sta
> L69: - **Multiple AI providers**: Connect OpenAI-compatible, OpenAI Responses, and Anthropic providers, fetch and test m

## 星数曲线

```mermaid
xychart-beta
    title "Shizuku-Yume/Novelive 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-18", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `b3a889b26eb1` · [字段定义](../../DATASET.md)*
