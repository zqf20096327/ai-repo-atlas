# zynordev/mihenk

⭐ 3 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/zynordev/mihenk) · [官网](https://mihenkai.com.tr) · 组织维护

**面向土耳其语用户的 AI 助手：iPhone/Android/Web 三端**

基于 Expo/React Native 的土耳其语 AI 助手，覆盖聊天、文档读取（PDF/Word/Excel 等）、PDF 文档生成、几何图形与函数图表绘制、语音输入与合成。后端由 Rust 文档服务（BM25 选段）、Python PDF/语音服务与 CPU 上运行的 llama-server 模型组成；聊天服务器与模型权重不在本仓库内。聊天记录仅存于设备（SQLite/IndexedDB），服务器不保存消息内容。Web 端可直接访问，Android 提供 APK，iPhone 走 TestFlight。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档问答用 BM25 按预算（9,000 token）选取相关章节，含土耳其语词根处理
- 单一代码库运行 iPhone/Android/Web 三端，响应经 SSE 流式输出
- 7 个土耳其语向模型可并排对比，模型清单由服务器 katalog.json 下发
- 模型设计的文档在 bwrap 沙箱（无网络）中渲染 PDF，形状坐标由代码而非模型计算

## 适用场景

- 在手机或浏览器上用土耳其语与多个模型对话并对比回答
- 上传 PDF/Office 文档提问，只发送相关章节
- 用自然语言让 AI 生成租赁合同等 PDF 文档
- 语音打字或与助手双向语音对话

## 场景标签

`AI 助手` `文档问答` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: Türkçe yapay zekâ asistanı: iPhone, Android ve web. Sohbet eder, belge okur, PDF hazırlar, şekil ve grafik çizer, se
> L26: - **Belge okuma:** PDF, Word, Excel, sunum, OpenDocument, CSV, RTF, HTML ve metin. Belgenin yalnız soruyla ilgili b
> L98: - Her model ayrı bir `llama-server` sürecidir; önlerinde tek bir ağ geçidi durur (`server.mjs`).

## 星数曲线

```mermaid
xychart-beta
    title "zynordev/mihenk 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ce717ec68e4d` · [字段定义](../../DATASET.md)*
