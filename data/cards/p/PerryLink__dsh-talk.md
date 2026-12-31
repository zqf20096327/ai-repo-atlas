# PerryLink/dsh-talk

⭐ 23 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-talk) · [官网](https://www.npmjs.com/package/dsh-talk) · 个人维护 · 中文 README

**DSH 的语音优先插件：麦克风语音输入与 TTS 朗读回复**

面向 DeepSeek Harness（DSH）Web UI 的社区插件，在输入框旁加入麦克风录音与语音转文字（浏览器 Web Speech、FunASR、本地 whisper.cpp 三级降级），并提供 speak 工具让模型朗读回复（浏览器语音、edge-tts、本地 piper），回合完成、待审批、出错时可静音播报，开口即打断。音频字节不进入模型上下文，仅导出 audioPath；本地引擎可执行文件与模型需用户自行安装，需 DSH >=0.4.0-rc.1 与 Node >=24.9.0。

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

- STT/TTS 多引擎阶梯降级（web/funasr/whisper、browser/edge-tts/piper）
- 说话即打断与 VAD 能量静音停录、可选自动提交
- 回合完成、待审批、出错的非阻塞语音播报
- 本地合成音频导出至受限目录并按时间与数量自动清理

## 适用场景

- 在 DSH Web UI 里按下麦克风用语音下指令并回填草稿
- 让模型把长回复朗读出来，开车或离开屏幕时听结果
- 用 whisper+piper 组合实现零外联的本地双向语音交互

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L13: > 社区插件，与 DeepSeek 官方无关。唯一上游仓库：PerryLink/dsh-talk（Gitee 镜像）。
> L27: `dsh-talk` 为 DeepSeek Harness 构建完整的语音优先（voice-first）会话闭环：输入框旁增加麦克风录音与语音转文字（支持浏览器 Web Speech、FunASR HTTP 服务或本地 `whis
> L89: DSH `>=0.4.0-rc.1 <0.5.0-0` · Node `>=24.9.0 <25 || >=26.13.1` · 客户端 `web` · 协议 `harness-profile` · 许可证 `Apache-2.0

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-talk 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-28", "2026-12-31"]
    y-axis "stars" 21 --> 24
    line [23, 22, 23, 23]
```

2026-12-01 23 → 2026-12-31 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `539e6f0b5ebd` · [字段定义](../../DATASET.md)*
