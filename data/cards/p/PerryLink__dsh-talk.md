# PerryLink/dsh-talk

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-talk) · [官网](https://www.npmjs.com/package/dsh-talk) · 个人维护 · 中文 README

**给 DeepSeek Harness 加语音输入与朗读输出的插件**

以 DSH 插件形式安装（dsh plugin add dsh-talk），为 DeepSeek Harness 会话补上语音两端：输入端麦克风按钮经浏览器 Web Speech、FunASR HTTP 服务或本地 whisper.cpp 转写并回填输入框；输出端提供 speak 工具让 agent 朗读回复，支持浏览器语音、edge-tts、piper 三档引擎。回合完成、待审批、出错三类事件自动播报，说话即打断播放。整个过程可全程离线、无云端账号；本地引擎的可执行文件与模型需另行安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- speak 工具支持 browser/edge-tts/piper 三种 TTS 引擎，本地合成音频导出为文件并附 audioPath
- STT 支持 Web Speech、FunASR、whisper.cpp，转写回填输入框或直接提交
- 说话即打断（talk/interrupt 通道）与三类事件语音播报（带静音开关）
- 音频字节不进入模型上下文与会话日志，导出目录有时间/数量二维清理

## 适用场景

- 通过语音向 DSH agent 下指令，转写自动回填输入框
- 让 agent 把回复念出来， hands-free 跟进会话进展
- 回合完成、待审批、出错时获得语音提醒

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L11: DeepSeek Harness 的 voice-first 会话闭环：语音转写回填输入框、`speak` 工具让 agent 朗读回答，回合完成/待审批/出错都有语音播报；语音引擎可全部留在本机。
> L34:  社区插件，与 DeepSeek 官方无关。唯一仓库：<https://github.com/PerryLink/dsh-talk>（Gitee 为镜像）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-talk 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-02", "2026-12-20"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 22, 22]
```

2026-11-21 21 → 2026-12-20 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `66ac893c774a` · [字段定义](../../DATASET.md)*
