# feiflyfly/SmartAppDrawer

⭐ 3 · Java · MIT · 推送 2026-12-31 · [GitHub](https://github.com/feiflyfly/SmartAppDrawer) · 个人维护 · 中文 README

**Android 应用分类抽屉：AI 加本地规则自动细分应用标签**

零第三方依赖的 Android 启动器补充工具，将已装应用按细分标签自动归类。机制上先走内置本地规则与高置信度「已知:」提示，再由用户自配接口的 AI 流式 3 路并发分类，支持一应用多标签、拼音首字母搜索直启、边缘悬浮窗与 JSON 配置备份（排除 API Key）。提供 v2.6.3 APK 直接安装，Android 8.0+ 可用；AI 分类需用户自行配置模型接口，本地 Ollama 可免 Key 完全离线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地规则 + 流式 3 路并发 AI 分类，一应用多标签
- 内置 7 组预设：Gemini/DeepSeek/通义千问/硅基流动/魔搭/本地 Ollama/OpenAI 兼容
- API Key 经 Keystore AES-256-GCM 加密，仅 localhost 允许 HTTP
- 纯原生 Java 11 零第三方依赖，APK 约 225KB

## 适用场景

- 应用装了几百个想自动分成精准小类
- 不想上传应用数据到云端，用本地 Ollama 离线分类
- 通过拼音首字母快速搜索并启动应用

## 场景标签

 · 领域:Android 桌面工具

## 证据(README 行号)

> L3:  为「强迫症懒人」打造的零第三方依赖 Android 智能应用分类抽屉
> L60: |**本地 Ollama（免 Key）**|`qwen2.5:7b`|直连 `http://127.0.0.1:11434/v1`，完全离线无外网上传|

## 星数曲线

```mermaid
xychart-beta
    title "feiflyfly/SmartAppDrawer 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7d1d02966dac` · [字段定义](../../DATASET.md)*
