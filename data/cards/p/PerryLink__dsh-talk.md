# PerryLink/dsh-talk

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PerryLink/dsh-talk) · [官网](https://www.npmjs.com/package/dsh-talk) · 个人维护 · 中文 README

**为 DeepSeek Harness 加语音闭环的社区插件：说与听都能打断**

以 DSH 插件形式（dsh plugin --profile web add）为 DeepSeek Harness 的 Web UI 提供双向语音能力：输入框麦克风按钮录音并经 STT 回填草稿，speak 工具将模型回复经 TTS 朗读，回合完成/待审批/出错事件可静音播报，开口即打断播放。STT 支持 Web Speech/FunASR/whisper.cpp 阶梯降级，TTS 支持浏览器/edge-tts/piper。零配置可用浏览器引擎；本地引擎需用户自行安装可执行文件与模型。音频字节不进入模型上下文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- STT（auto/web/funasr/whisper）与 TTS（auto/browser/edge-tts/piper）双阶梯降级
- 说话即打断播报，MediaRecorder 能量 VAD 自动停录
- 本地 TTS 音频导出到受限目录并返回 audioPath，供其他插件复用
- 全离线组合：whisper.cpp + piper 零外联

## 适用场景

- 在 DSH Web UI 中用语音与 agent 对话并让回复被朗读
- 配置 whisper.cpp/piper 实现完全离线的本地语音交互
- 让回合完成、待审批等事件语音播报提醒

## 场景标签

`语音 Agent` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L23: `dsh-talk` 为 DeepSeek Harness 构建完整的语音优先（voice-first）会话闭环：输入框旁增加麦克风录音与语音转文字（支持浏览器 Web Speech、FunASR HTTP 服务或本地 `whis
> L13: > 社区插件，与 DeepSeek 官方无关。唯一上游仓库：PerryLink/dsh-talk（Gitee 镜像）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-talk 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-27"]
    y-axis "stars" 21 --> 24
    line [23, 22, 22]
```

2026-11-28 23 → 2026-12-27 22（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f6d31735b9e1` · [字段定义](../../DATASET.md)*
