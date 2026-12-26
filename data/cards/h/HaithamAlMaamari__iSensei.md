# HaithamAlMaamari/iSensei

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/HaithamAlMaamari/iSensei) · [官网](https://haithams.info/isensei) · 个人维护

**Windows 屏幕指导应用：指出按钮并用英语/阿拉伯语讲解，不代替点击**

面向 Windows 用户的屏幕操作指导应用：用户按 Ctrl+Shift+Space 提问后，应用识别界面控件位置并在屏幕上指出目标按钮，同时朗读讲解。采用两家不同厂商的模型交叉确认机制，不一致时回答 not sure。界面与语音支持英语和阿拉伯语（含 RTL 界面），可接入企业自有 how-to 页面作回答来源，提交问题前隐藏密码与卡号。仅支持 Windows 10/11、只接受键入提问，通过 Anthropic 与 Gemini API key 调用模型，安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双模型交叉确认控件识别，不一致时回答 not sure 而非猜测
- 英语与阿拉伯语界面、识别与朗读，支持 RTL
- 仅查看被询问窗口，提交前隐藏密码与卡号
- 支持企业自有 how-to 页面回答（preview）

## 适用场景

- 在 LibreOffice Calc、Paint 等应用中查找某个功能按钮的位置与用法
- 阿拉伯语用户以母语获得软件界面操作指导
- 团队将自己的 how-to 文档接入，回答员工软件使用问题

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: An AI teacher for Windows that points at the button you need and tells you what it does, in English or Arabic. It ne
> L11: Two models from different companies must agree on the control before iSensei points. If they don't, it says "not su
> L31: 2. Follow the short setup in the window that opens: paste an Anthropic API key and a Google Gemini API key, and iSe

## 星数曲线

```mermaid
xychart-beta
    title "HaithamAlMaamari/iSensei 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cfdae585ee68` · [字段定义](../../DATASET.md)*
