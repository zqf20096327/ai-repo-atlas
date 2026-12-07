# sunerpy/voltip

⭐ 149 · Rust · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/sunerpy/voltip) · [官网](https://voltip.firlab.app/) · 个人维护 · 中文 README

**四平台按住说话的听写应用：本地或云端识别并可选 AI 润色**

面向 Windows/Linux/macOS/Android 的按住说话听写工具：按住全局热键录音，通过云服务或本机模型完成语音识别，可选 LLM 清理文本后粘贴到焦点应用。支持个人词典、替换规则、场景化润色、最长两小时的长录音与 SRT 导出；Android 手机可独立使用或经 Noise XX 端到端加密配对作为电脑的麦克风与键盘。提供脚本安装、多种安装包、无头命令行与自托管识别部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 云识别（OpenAI/Groq/国内多家等）与本地识别（Qwen3-ASR、SenseVoice、Paraformer、MedASR）
- LLM 文本润色、语音编辑（选中文本后口述改写）与场景联动
- 手机与电脑 QR/6 位码配对，Noise XX 握手端到端加密
- OpenAI 兼容的本地识别服务与 Linux 服务器 vLLM+Qwen3-ASR 一键自托管部署

## 适用场景

- 在各应用中按热键口述输入文字，替代打字
- 录制会议/课程长录音并导出字幕或摘要
- 用手机当电脑的麦克风与键盘，或在手机上独立听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L16: Voltip is a dictation app for Windows, Linux, macOS and Android. On the computer it records while
> L39:  Speech, Tencent Cloud, iFlytek, Baidu and StepFun can also recognise while you speak. On-device:
> L47: - Clean-up by an LLM (OpenAI, Groq, Google AI Studio, xAI Grok, Mistral AI, SiliconFlow, Alibaba

## 星数曲线

```mermaid
xychart-beta
    title "sunerpy/voltip 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 16 --> 161
    line [28, 93, 97, 98, 105, 106, 109, 111, 112, 116, 126, 129, 130, 137, 138, 139, 140, 141, 142, 145, 146, 149]
```

2026-11-07 28 → 2026-12-07 149（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a9a2e9c370cc` · [字段定义](../../DATASET.md)*
