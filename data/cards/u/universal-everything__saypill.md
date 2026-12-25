# universal-everything/saypill

⭐ 16 · Swift · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/universal-everything/saypill) · [官网](https://saypill.universaleverything.io/) · 组织维护

**Mac 本地听写工具：按键说话，语音在设备上转文字**

面向 macOS 用户的听写工具：按住 Fn 说话即转为文字，语音识别完全在本机运行，无账号、无服务器、无跟踪。支持 Fn 双击连续录音，文本后处理包括分段、邮件称谓/落款与相似音词词典；语音模型可切换，支持 Cohere Transcribe 2.0 Nano 与 Parakeet Ultra，模型在说话时加载、闲置时释放内存。以自有输入源方式在光标处输出文字，不能控制其他应用。要求 macOS 14+，为 Apple silicon 设计；提供构建脚本供自行编译。许可证为 PolyForm Shield 1.0.0，源可用但不得用于竞争产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端语音转文字，语音数据不离开本机
- Fn 按住/双击两种录音触发方式
- 可切换语音模型：Cohere Transcribe 2.0 Nano（14 语种）与 Parakeet Ultra（25 语种）
- 模型按需加载、闲置释放内存

## 适用场景

- 不想打字时用语音写邮件和文档
- 需要语音数据不离开本机的隐私敏感听写
- 为相似音人名/术语维护本地词典提高准确度

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Talk. Your Mac types.** Free dictation for your Mac: hold **Fn**, say it, done. No cloud, no account, and your voi
> L9: - **Private:** speech becomes text on your Mac. No account, no server, no tracking.
> L13: - **Swappable speech models:** Cohere Transcribe 2.0 Nano (455 MB, 14 languages) or Parakeet Ultra (631 MB, 25 lang

## 星数曲线

```mermaid
xychart-beta
    title "universal-everything/saypill 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 13 --> 17
    line [14, 16, 16]
```

2026-12-23 14 → 2026-12-25 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2f0b5a1c7c0d` · [字段定义](../../DATASET.md)*
