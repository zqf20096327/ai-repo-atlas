# akshinmrv/Voxa

⭐ 27 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/akshinmrv/Voxa) · [官网](https://voxa.servoogle.com) · 组织维护

**本地运行的开源视频配音工具：翻译并保持台词与说话者同步**

对视频执行转写（Whisper）、翻译、语音合成并混回音轨，生成配音视频；核心机制是逐行按原台词起始时间定位，配合加速上限、暂停补偿与 LLM 精简译文，避免误差累积导致配音漂移。提供 Windows 安装包、CLI、桌面应用 Voxa Studio 与 Docker 镜像。默认引擎免费、无账户无 API key；依赖的引擎与模型各有自己的许可条款，XTTS 权重禁止商用，Edge/Google 默认端点许可状态未明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐行时间对齐策略（±0s 起始、≤1.25× 加速、≤0.4s 延迟补偿）防止配音漂移
- 支持 5 个翻译器与 7 个语音引擎，含声音克隆（Chatterbox/VoxCPM2/XTTS）
- Ollama 本地翻译 + 本地语音时，模型下载后可完全离线运行
- 可对自身输出转写打分（--quality-gate）用于对比引擎效果

## 适用场景

- 把教学或演讲视频配音成其他语言且台词与说话者对齐
- 在配音前人工校对译文再合成
- 本地离线环境下完成转写、翻译与语音合成全流程
- 为不同语言挑选音质合适的语音引擎并量化对比

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L16: Voxa transcribes a video with Whisper, translates what was said, speaks the translation in a
> L133: |Stage|Default|Other options|
> L164: Voxa's own code is MIT, and none of its required dependencies is GPL. The engines and models it

## 星数曲线

```mermaid
xychart-beta
    title "akshinmrv/Voxa 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-21"]
    y-axis "stars" 19 --> 28
    line [20, 22, 23, 24, 25, 26, 27, 27]
```

2026-11-22 20 → 2026-12-21 27（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `81867ffb15bc` · [字段定义](../../DATASET.md)*
