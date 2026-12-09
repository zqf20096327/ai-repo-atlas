# Gongji-hub/zhixiaoda-apply

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/Gongji-hub/zhixiaoda-apply) · [官网](https://zhixiaoda.net) · 组织维护 · 中文 README

**求职者用 AI 自动填写招聘官网网申表的 Chrome/Edge 扩展**

面向校招/社招求职者的浏览器扩展（Manifest V3，Chrome/Edge 120+）：导入本地 PDF/DOCX/TXT/Markdown 简历并在浏览器内解析，配合用户自配的支持 Tool Calling 的 OpenAI 兼容模型 API，在招聘表单页一键自动填表、自动挂载简历原件上传、三层回读核验防假成功，并执行只读整表核查遗漏项供面板内补填。内置 Moka/飞书 Formily/Phoenix/AntD/Element 控件适配；数据全部存于浏览器本地 storage，无自建中转服务器；最终提交由用户本人完成。需 Node.js 22.12+ 从源码构建后加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地简历解析（PDF/DOCX/TXT/Markdown，≤10MB/8万字）与原件自动挂载上传
- 兼容任意 OpenAI Chat Completions 接口（BYOK），含 DeepSeek/通义/Ollama/vLLM
- 三层回读核验与独立只读整表遗漏巡检
- 内置 Moka/飞书 Formily/Phoenix/AntD/Element 招聘控件适配，未知控件受控视觉探索并本机缓存配方

## 适用场景

- 在美团/腾讯/阿里等校招官网一键填写网申表单
- 自动上传简历 PDF 原件并处理解析覆盖弹窗
- 核查已填表单的遗漏必填项并在面板内补填
- 使用本机 Ollama/vLLM 模型离线化填写简历信息

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: 职小搭 · 网申助手 — 导入本地简历与自配模型 API，在招聘官网一键悬浮填表
> L62:  识别招聘表单页自动浮现右下角「一键填写简历」胶囊；顶部毛玻璃悬浮卡实时呈现 <code>页面扫描 → 自动填写 → 字段核查 → 核对提交</code> 进度，支持折叠为冰蓝单行胶囊，切换标签页自动暂停。
> L77:  原生接入任意支持 Tool Calling 的 OpenAI Chat Completions 接口，涵盖 DeepSeek、OpenAI、通义千问及本机 Ollama / vLLM 等，设置页内置连通性与延迟测试。

## 星数曲线

```mermaid
xychart-beta
    title "Gongji-hub/zhixiaoda-apply 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2fc7e1f861c8` · [字段定义](../../DATASET.md)*
