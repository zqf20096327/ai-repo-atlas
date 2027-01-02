# suhuicongzhi123/LocalMaxxer-zh-CN

⭐ 18 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/suhuicongzhi123/LocalMaxxer-zh-CN) · 个人维护 · 中文 README

**为 LocalMaxxer 0.3.0 桌面应用提供简体中文界面汉化补丁**

面向本地大模型桌面应用 LocalMaxxer 0.3.0 的非官方简体中文语言包：在不修改模型、推理引擎与业务逻辑的前提下，通过运行时 DOM 翻译器（约 860 条精确词条 + 250 条模板规则）覆盖引导、设置、对话、任务、视频、图像等界面文案。提供一键安装脚本与可完整还原英文的卸载脚本，安装时备份原始界面文件，卸载自动还原。仅适配 Windows 安装版 0.3.0，版本校验不一致时拒绝修改，不翻译模型输出与用户输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时 DOM 翻译器覆盖约 860 条精确词条 + 250 条模板规则
- 一键安装/卸载脚本，卸载完整还原英文界面，备份目录无残留
- 通过 MutationObserver 支持带数字、模型名的动态句子翻译
- 明确排除 AI 输出、用户对话、代码块等区域，避免误翻

## 适用场景

- 在 Windows 上让 LocalMaxxer 界面显示简体中文
- 升级 LocalMaxxer 后重新应用中文界面补丁
- 补充或修改翻译词条并自行构建翻译文件

## 场景标签

 · 领域:桌面工具/本地化

## 证据(README 行号)

> L7: 为 **LocalMaxxer 0.3.0** 制作的第三方简体中文界面补丁 / 中文语言包。
> L9: LocalMaxxer 是由 Rust + Vulkan 引擎驱动的本地大模型桌面应用（官方仓库），0.3.0 版官方界面只有英文、没有 i18n 语言包机制。本补丁在不修改模型、推理引擎和业务逻辑的前提下，通过界面层翻译器实现简体
> L150: - 本仓库为**非官方第三方汉化补丁**，与 LocalMaxxer 作者及 contributors 无关联；LocalMaxxer 名称、图标及相关权利归其原作者所有。

## 星数曲线

```mermaid
xychart-beta
    title "suhuicongzhi123/LocalMaxxer-zh-CN 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 15
    line [9, 14, 14]
```

2026-12-31 9 → 2027-01-02 14（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `15ebcacd4876` · [字段定义](../../DATASET.md)*
