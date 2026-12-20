# andykear/FileMaker-XMLsnippet-Claude-Skill

⭐ 20 · CC-BY-4.0 · 推送 2026-11-18 · [GitHub](https://github.com/andykear/FileMaker-XMLsnippet-Claude-Skill) · [官网](https://clockworkct.co.uk) · 组织维护

**给 FileMaker 开发者的脚本 XML 逆向规范，打包为 Claude skill**

对 FileMaker 未公开的 fmxmlsnippet 剪贴板 XML 格式做的逆向工程规范：通过生产环境往返测试记录了截至 FileMaker 26.1 的全部脚本步骤 ID、规范 XML 骨架、元素顺序约束，以及变量名丢失、calculation 槽错绑等静默失败模式。打包为 Claude skill，采用渐进加载（核心规则加按需读取的步骤类别文件）控制 token 用量；参考文件为纯 markdown，声明格式规则与模型无关，可被其他 LLM 或工具集成。粘贴环节以 MBS Plugin 在 FileMaker 2024/2025 下测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 FileMaker 2026 26.02 全部 222 个步骤 ID，26.1 专属步骤以 [26.1+] 标注
- 记录 Set Variable 名称丢失、calculation 槽错绑等静默失败模式
- 渐进加载结构：简单任务较 v1.10 减少约 55% 参考 token
- 参考文件为纯 markdown，格式规则声明为模型无关

## 适用场景

- 让 Claude 生成可直接粘贴进 FileMaker 的脚本 XML
- 粘贴前审查现有 fmxmlsnippet 是否违反粘贴处理器规则
- 为自建的 FileMaker XML 生成工具集成该格式规范
- 搭配 DDR 附加上下文，用真实字段/布局/脚本名生成脚本

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: Reverse-engineered specification of FileMaker's undocumented `fmxmlsnippet` clipboard format. Every step ID, element
> L30: The specification is packaged as a Claude skill with progressive loading: the model reads core rules plus only the 
> L38: The specification is packaged here as a Claude skill, but the format rules are model-agnostic. The reference files 

## 星数曲线

```mermaid
xychart-beta
    title "andykear/FileMaker-XMLsnippet-Claude-Skill 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-21 20 → 2026-12-20 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6fc058a45d15` · [字段定义](../../DATASET.md)*
