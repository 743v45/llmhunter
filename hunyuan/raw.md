# 腾讯混元 Hunyuan（腾讯）— 原始数据

- 来源：agent 检索 hunyuan.cloud.tencent.com / yuanbao.qq.com / 腾讯云官方文档；tvly 补全计费缺口
- 检索日期：2026-06-14
- 说明：以下为官方文档事实摘录，带来源链接。可靠度沿用 agent / tvly 结论。

## 计费/套餐（原始）

### TokenHub Coding Plan（聚合平台，非仅混元）

腾讯混元通过**腾讯云 TokenHub** 提供 Coding Plan，聚合多家厂商模型（MiniMax / Kimi / GLM 等），按订阅打包。

**用量限制**：

| 档位 | 5h | 周 | 月 |
|------|-----|-----|-----|
| 低档 | ~1,200 次 | ~9,000 次 | ~18,000 次 |
| 高档 | ~6,000 次 | ~45,000 次 | ~90,000 次 |

来源：[TokenHub Coding Plan 概述](https://cloud.tencent.com/document/product/1823/130092)。可靠度：高。

### Token Plan 个人版

- **通用 Token Plan**：覆盖通用模型调用
- **Hy Token Plan**：覆盖混元系列

来源：[Token Plan 个人版](https://cloud.tencent.com/document/product/1823/130060)。可靠度：高。

### Hy3 preview Token Plan

- 个人版最低 **¥28/月**，适合 Coding 和智能体场景。

来源：[新浪 Hy3 报道（2026-04-23）](https://finance.sina.cn/stock/jdts/2026-04-23/detail-inhvnxny5341805.d.html)。可靠度：高。

> 历史记录：原计费"未找到明确价格/编程订阅"，tvly 补全后确认为 TokenHub Coding Plan（聚合平台）+ Hy3 Token Plan ¥28/月起。

## 主力模型（原始）

### 通用 / 推理模型

- **Hunyuan-Turbos**：MoE 架构，389B 总参 / 52B 激活，复杂逻辑推理、多轮对话
- **Hunyuan-T1**：推理模型
- **Tencent HY 2.0 Instruct / Think**：2026-06-22 下线

### TokenHub 聚合可用模型清单

- Tencent HY 2.0 Instruct / Think（2026-06-22 下线）
- Hunyuan-T1
- Hunyuan-TurboS
- MiniMax-M2.5
- Kimi-K2.5
- GLM-5

来源：[TokenHub Coding Plan 概述](https://cloud.tencent.com/document/product/1823/130092)。可靠度：高。

## 编程工具 / Agent（原始）

### API 协议兼容（双端点）

- **OpenAI 协议**：`https://api.lkeap.cloud.tencent.com/coding/v3`
- **Anthropic 协议**：`https://api.lkeap.cloud.tencent.com/coding/anthropic`

### 支持的编程工具

- ✅ **Claude Code**：通过 Anthropic 协议端点
- ✅ **Cursor / Cline / Roo Code**：通过 OpenAI 协议端点
- ✅ **OpenAI SDK**：官方兼容

来源：[TokenHub Coding Plan 概述](https://cloud.tencent.com/document/product/1823/130092)。可靠度：高。

## 多模态支持（原始）

- 主要为**文本/图像输入**理解，无原生图像/视频生成。

> 可靠度：中（官方文档未详述多模态生成，需进一步确认）。

## 长上下文（原始）

- **256K**：Hunyuan-Turbos 上下文长度

> 可靠度：中（需确认输出上限）。

## 未找到（明确缺口，勿编造）

- 多模态生成能力官方文档未详述
- 长上下文输出上限未明确
