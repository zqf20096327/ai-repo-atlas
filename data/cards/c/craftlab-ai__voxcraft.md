# craftlab-ai/voxcraft

⭐ 6 · HTML · MIT · 推送 2026-12-06 · [GitHub](https://github.com/craftlab-ai/voxcraft) · [官网](https://craftlab-ai.github.io/voxcraft/) · 个人维护

**给自有文本（同人小说/有声书）做多角色神经语音合成的工具**

面向想用自己的文本（同人小说、草稿）生成多语音频的用户：解析器按葡语/英语引号、破折号与"说"类动词拆分旁白与对白，用户可在界面复核每行说话人，再按角色分配不同神经语音合成音频。提供两种模式：纯浏览器模式用 Web Speech API 零安装运行；本地 Flask 后端模式经 edge-tts 生成 MP3，用 ffmpeg 拼接，并支持章节分页、情绪与语速调节、发音词典与本地书架。语音数据经微软语音服务处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PT-BR/EN 对话解析器，无法归属的台词标记为 ??? 供复核
- 浏览器模式零安装（Web Speech API），后端模式经 edge-tts 生成 MP3
- 每角色独立语音、节奏与音调可调，支持 10 种语言的语音
- 发音词典、简单音效与环境音乐混合，语速 0.75x–2x

## 适用场景

- 把自己的同人小说转成多语音频收听
- 听草稿章节并检查每句由谁说
- 给长文本生成带情绪变化的角色朗读 MP3

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: Motor e leitor neural multi-voz com IA para roteiros, diálogos e audiolivros — parte do laboratório **CraftLab AI**.
> L28: - MP3 completo com vozes neurais, gerado pelo servidor local.
> L68: 3. **Síntese**: no navegador via Web Speech API; no backend via edge-tts (vozes neurais, usado como ferramenta exte

## 星数曲线

```mermaid
xychart-beta
    title "craftlab-ai/voxcraft 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-09 6 → 2026-12-12 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a35a2b02fd9f` · [字段定义](../../DATASET.md)*
