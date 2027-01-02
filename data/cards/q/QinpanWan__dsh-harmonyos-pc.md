# QinpanWan/dsh-harmonyos-pc

⭐ 51 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/QinpanWan/dsh-harmonyos-pc) · 个人维护 · 中文 README

**让 DeepSeek Harness(dsh) 在鸿蒙桌面/平板上跑起来的适配方案**

针对 HarmonyOS 设备限制（无法加载原生 ELF/.node 模块、chmod 受限、不支持硬链接、无 bash）提供的 dsh 适配套件：包含八套面向 DeepSeek 前缀缓存优化的 Agent 对话预设、禁用原生依赖插件的启动补丁、node_modules 文件系统补丁脚本、插件安装器与自更新工具，以及防注入插件和 Copilot 接入插件。安装方式为 npm 安装 dsh 后拷贝预设与补丁，配套在线新手教程与 QQ 交流群。面向需要在鸿蒙桌面/平板端使用 dsh CLI Agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八套对话模式预设：通过静态前缀提升 DeepSeek 缓存命中率
- 启动补丁禁用依赖原生二进制的插件行，规避鸿蒙文件系统限制
- 纯 JS 零依赖：预设为 YAML、补丁为覆盖层、插件为零依赖纯 JS
- 附带防注入插件 dsh-prompt-antivirus 与 GitHub Copilot 接入插件 dsh-copilot

## 适用场景

- 在鸿蒙桌面或平板设备上运行 dsh Agent
- 为鸿蒙端 dsh 对话优化 DeepSeek 前缀缓存、降低 token 成本
- 在鸿蒙上做 DevEco 全链路开发（写 ArkTS 到真机启动）
- 把 dsh 工作区当知识库做检索问答与 Obsidian 双链笔记

## 场景标签

`AI 助手` `知识库管理` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: 让 DeepSeek Harness（dsh）在 **HarmonyOS / 鸿蒙** 设备上完整跑起来的全套适配方案。
> L30: > - **启动补丁** `harmony.patch.yml`（web）+ `harmony-headless.patch.yml`（headless）：禁用依赖原生二进制的插件行，让 dsh 不再启动即崩
> L43: - **启动补丁** `harmony.patch.yml`（web）+ `harmony-headless.patch.yml`（headless）：禁用依赖原生二进制的插件行，让 dsh 不再启动即崩

## 星数曲线

```mermaid
xychart-beta
    title "QinpanWan/dsh-harmonyos-pc 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 45 --> 52
    line [46, 48, 49, 50, 51, 51]
```

2026-12-04 46 → 2027-01-02 51（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `757ac4b0dddc` · [字段定义](../../DATASET.md)*
