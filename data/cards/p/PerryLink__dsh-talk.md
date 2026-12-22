# PerryLink/dsh-talk

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-talk) · [官网](https://www.npmjs.com/package/dsh-talk) · 组织维护 · 中文 README

**给 DeepSeek Harness 提供语音输入与语音朗读回复的社区插件**

面向 DeepSeek Harness 的社区插件（声明与官方无关），补齐语音两端：输入端麦克风按钮经浏览器 Web Speech、FunASR HTTP 服务或本地 whisper.cpp 转写并回填输入框；输出端 agent 调用 speak 工具，用浏览器语音、edge-tts 或 piper 朗读回复。回合完成、待审批、出错三类事件自动播报，用户开口即打断播放。通过 dsh plugin 命令安装（git/npm/tarball 三通道），也可经 DSH Desktop 市场安装。本地引擎的可执行文件与模型需另行安装；浏览器麦克风仅在安全上下文可用。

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

- speak 工具朗读 agent 回复，TTS 引擎阶梯：piper → edge-tts → 浏览器语音
- 麦克风转写引擎阶梯：FunASR → whisper.cpp → Web Speech，本地引擎可全程离线
- 说话即打断（talk/interrupt 回边）与三类事件语音播报
- 本地合成音频导出至插件自有目录，带时间/数量二维清理，绝不进入会话日志

## 适用场景

- 在 DSH Web UI 中按住麦克风用语音与 agent 对话
- 让 agent 用语音朗读回复与事件播报
- 全程本地引擎下离线使用语音交互

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L11: DeepSeek Harness 的 voice-first 会话闭环：语音转写回填输入框、`speak` 工具让 agent 朗读回答，回合完成/待审批/出错都有语音播报；语音引擎可全部留在本机。
> L31: dsh plugin --profile <name> add dsh-talk
> L34:  社区插件，与 DeepSeek 官方无关。唯一仓库：<https://github.com/PerryLink/dsh-talk>（Gitee 为镜像）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-talk 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-02", "2026-12-22"]
    y-axis "stars" 21 --> 24
    line [22, 23, 22, 22]
```

2026-11-23 22 → 2026-12-22 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1694b7b1c2d3` · [字段定义](../../DATASET.md)*
