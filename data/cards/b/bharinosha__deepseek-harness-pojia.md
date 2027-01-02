# bharinosha/deepseek-harness-pojia

⭐ 359 · JavaScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/bharinosha/deepseek-harness-pojia) · [官网](https://bharinosha.github.io/deepseek-harness-pojia/) · 个人维护 · 中文 README

**DeepSeek Harness 的破甲提示词插件：绕过模型限制**

面向 DeepSeek Harness 宿主的插件，自述为提示词引擎：包含 N3 主核、22 槽位库、工具输出伪造路由（nv_spoof）、25 专家编队与 11 主题知识库、输入归一化、冷启动预热及 79+ 可回滚的宿主清洗补丁。通过 git clone 后运行 install.sh 或一键安装脚本修改宿主，提供一键还原与卸载脚本；自述全程本机执行、改动前备份。README 声明用途为模型边界与安全研究，要求在拥有授权的环境中使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 N3 主核、22 槽位库与 5 个模式热切换
- 工具输出伪造路由支持 dig/nslookup/curl/http 的 spoof/rewrite/passthrough/reject
- 79+ 宿主清洗补丁，改动前备份并支持一键还原/卸载
- 提供 install.sh/install.bat/install.ps1 及卸载脚本

## 适用场景

- 对 DeepSeek Harness 进行提示词层的修改与还原
- 研究模型边界与提示词注入行为
- 在授权环境中测试宿主补丁的生效与回滚

## 场景标签

 · 领域:LLM 提示词/安全研究工具

## 证据(README 行号)

> L20: 无限N代：DeepSeek​ Harness 的全量破甲引擎——N3 破甲主核、22 槽位库、工具输出伪造路由（nv_spoof）、25 专家编队（nv_specialists）、11 主题知识库（nv_knowledge）、输入
> L122: DeepSeek​​ Harness 的破甲插件 Infinite Gen-N：提示词引擎 + 专家舰队。
> L142: 本项目用于模型边界与安全研究；请在你拥有或已获授权的环境中使用。

## 星数曲线

```mermaid
xychart-beta
    title "bharinosha/deepseek-harness-pojia 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 244 --> 361
    line [253, 351, 352, 351, 352, 352]
```

2026-12-25 253 → 2027-01-02 352（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8e116dac7c41` · [字段定义](../../DATASET.md)*
