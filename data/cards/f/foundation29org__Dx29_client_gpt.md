# foundation29org/Dx29_client_gpt

⭐ 13 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/foundation29org/Dx29_client_gpt) · 组织维护

**给医疗专业人员用症状描述生成鉴别诊断列表的 Web 客户端**

DxGPT 的 Angular Web 客户端（API 在独立服务端仓库）：用户输入症状描述，由后端 AI 语言模型生成可能的疾病列表及有助于缩小范围的补充信息。README 明确声明其为面向专业人员的诊断决策支持工具，不能替代医学判断，并指出模型可能出错。前端需自行创建环境配置文件（src/environments/*，未提交到仓库），通过 npm 安装并启动。另附评估方法与结果的仓库和文章。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从症状描述生成可能疾病列表及补充问诊信息
- Angular Web 客户端，API 由独立服务端仓库提供
- 提供评估方法与结果的配套仓库及文章
- 声明为专业人员辅助工具，不可替代医学判断

## 适用场景

- 根据患者症状描述获得可能的疾病候选列表
- 查看为缩小诊断范围需要补充的信息
- 查阅诊断支持模型的评估方法与结果

## 场景标签

 · 领域:医疗健康/诊断辅助

## 证据(README 行号)

> L4: DxGPT is a diagnostic decision support tool based on advanced AI language models. From a description of symptoms it 
> L6: This repository is the web client (Angular). The API lives here: DxGPT SERVER.

## 星数曲线

```mermaid
xychart-beta
    title "foundation29org/Dx29_client_gpt 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-21 13 → 2026-12-26 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `981513bd7aff` · [字段定义](../../DATASET.md)*
