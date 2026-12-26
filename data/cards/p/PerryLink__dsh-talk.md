# PerryLink/dsh-talk

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/PerryLink/dsh-talk) · [官网](https://www.npmjs.com/package/dsh-talk) · 个人维护 · 中文 README

**给 DeepSeek Harness 加语音闭环的插件：说话转文字、回复朗读、开口打断**

dsh-talk 是 DSH Web UI 的社区插件，通过 `dsh plugin` 命令安装，为代理会话增加语音优先闭环：输入框麦克风录音经浏览器 Web Speech、FunASR HTTP 或本地 whisper.cpp 转写回填草稿；`speak` 工具用浏览器语音、edge-tts 或本地 piper 朗读模型回复；回合完成、待审批、出错事件自动播报并可静音；开始说话即打断播报，支持能量 VAD 自动停录。默认零配置，音频字节不进入模型上下文；本地引擎可执行文件与模型需用户自行安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- STT 四档阶梯降级：auto/web/funasr/whisper；TTS 四档：auto/browser/edge-tts/piper
- 说话即打断与 MediaRecorder 能量 VAD 自动停录
- 音频仅写入受限导出目录（二维自动清理），永不进入模型上下文
- 32 个配置键，全离线可用 whisper+piper 组合

## 适用场景

- 在 DSH Web 界面用语音与代理对话而不用打字
- 让代理朗读回合结果、审批请求与错误提示
- 局域网离线环境下搭建本地双向语音交互

## 场景标签

`语音合成` `语音识别` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L23: `dsh-talk` 为 DeepSeek Harness 构建完整的语音优先（voice-first）会话闭环：输入框旁增加麦克风录音与语音转文字（支持浏览器 Web Speech、FunASR HTTP 服务或本地 `whis
> L38: - **多引擎双向语音通道**：STT 支持 `auto` / `web` / `funasr` / `whisper` 阶梯降级；TTS 支持 `auto` / `browser` / `edge-tts` / `piper` 

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-talk 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-26"]
    y-axis "stars" 21 --> 24
    line [23, 22, 22]
```

2026-11-27 23 → 2026-12-26 22（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `f2c0ed15402c` · [字段定义](../../DATASET.md)*
