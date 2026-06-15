# 百川（百川智能）— 原始数据

- 来源：agent 检索 baichuan-ai.com / platform.baichuan-ai.com 官方文档
- 检索日期：2026-06-14
- 说明：以下为官方文档事实摘录，带来源链接。可靠度沿用 agent 结论。

## 计费/套餐（原始）

### API 按 Token 计价（平台.baichuan-ai.com/prices）

| 模型 | 输入价格（元/千 tokens）| 输出价格（元/千 tokens）| 上下文长度 | 来源 |
|------|---------------------------|---------------------------|------------|------|
| Baichuan-M3-Plus | 0.005 | 0.009 | 32k | |
| Baichuan-M3 | 0.01 | 0.03 | 32k | |
| Baichuan-M2-Plus | 0.01 | 0.03 | 32k | |
| Baichuan-M2 | 0.002 | 0.02 | 32k | |
| Baichuan4-Turbo | 0.015（合计）| - | 32k | |
| Baichuan4-Air | 0.00098（合计）| - | 32k | |
| Baichuan4 | 0.1（合计）| - | 32k | |
| Baichuan3-Turbo-128k | 0.024（合计）| - | 128k | |

- 合计价格 = 输入+输出合并计费。
- 新用户赠送金：80 元（有效期 3 个月），约 1000 万 tokens（按 Baichuan2-Turbo 计算）。

来源：[platform.baichuan-ai.com/prices](https://platform.baichuan-ai.com/prices)

### 增值服务

| 服务 | 价格 |
|------|------|
| 搜索增强服务 | 0.03 元/次 |
| 医疗搜索 | 0.03 元/次 |
| 向量化模型 | 0.0005 元/千 tokens |
| 文件存储 | 1.5 元/GB/天 |

来源：同上

### 开源模型本地部署

- 开源模型（Baichuan-M 系列、Baichuan2 系列）可通过 GitHub 下载，支持本地部署。
- 要求：4090 单卡可部署。
- 商业授权需申请。

来源：[www.baichuan-ai.com](https://www.baichuan-ai.com)

## 主力模型（原始）

### 通用模型

- **Baichuan4-Turbo**：企业场景优化，高性价比，更快速度
- **Baichuan4-Air**：MoE 架构，极致性价比，0.98 厘/千 token
- **Baichuan4**：Search Agent、长窗口、多模态，SuperCLUE 评测国内第一

### 医疗模型（M 系列）

- **Baichuan-M3**：2350 亿参数，HealthBench 评测 65.1 分（开源最强），满血问诊能力，支持 reasoning_content 思考链
- **Baichuan-M2**：320 亿参数，HealthBench 评测 60.1 分，32K 长上下文推理模型
- **Baichuan-M1**：140 亿参数，首个医疗增强模型，20T 医疗语料

### 早期开源模型

- Baichuan2-13B：130 亿参数，多语言
- Baichuan2-7B：70 亿参数，低成本部署
- Baichuan-13B：130 亿参数，中英双语
- Baichuan-7B：70 亿参数，中英双语

来源：[www.baichuan-ai.com](https://www.baichuan-ai.com)

## 多模态支持（原始）

### 多模态输入

- 支持文本、图像、音频、视频作为输入。
- 模型：**Baichuan-Omni-1.5**（端到端多模态理解与生成模型）。
- 基于 Qwen2.5-7B 构建。

### 多模态生成

- 支持文本和音频生成。
- 支持长音频和视频流处理。
- 支持多语言对话。

### 文档理解

- 支持 PDF、Word 文档分析。
- 支持上传图像作为补充材料。

来源：agent 综合官方文档。可靠度：中（未在官方文档中找到 Baichuan-Omni-1.5 的详细信息，第三方来源可能不准确）。

## 编程工具 / Agent（原始）

### API 协议兼容

- **支持 OpenAI 兼容端点**：`base_url = https://api.baichuan-ai.com/v1/`
- 可使用 OpenAI SDK 调用
- 支持 function calling（工具调用）

### 支持的编程工具

- ✅ **Claude Code / Cline / Cursor**：理论上支持，可通过配置自定义 API 端点使用。
- ✅ **Roo Code**：同上。
- ✅ **OpenAI SDK**：官方示例支持。

### 本地部署

- 开源模型支持本地部署（需 4090 单卡）。
- 需通过 GitHub 下载模型权重。
- 商用需获取商业授权。

来源：[platform.baichuan-ai.com/docs](https://platform.baichuan-ai.com/docs)。可靠度：高。

## 长上下文（原始）

### 最大上下文长度

- **192k**：Baichuan2-Turbo-192k（已下线，路由至 Baichuan3-Turbo-128k）
- **128k**：Baichuan3-Turbo-128k
- **32k**：大部分主力模型（Baichuan4 系列、M3、M2 系列）

来源：[platform.baichuan-ai.com/prices](https://platform.baichuan-ai.com/prices)。可靠度：高。

## 工具 / MCP（原始）

### 内置工具支持

- ✅ **联网搜索**：web_search 工具，0.03 元/次，支持 performance_first 和 quality_first 两种模式
- ✅ **知识库检索**：retrieval 工具，支持企业知识库
- ✅ **函数调用**：function 工具，支持自定义函数（与 OpenAI function calling 兼容）
- ❌ **代码执行**：未找到代码执行沙盒工具
- ❌ **MCP 支持**：未找到 MCP（Model Context Protocol）相关支持

### 特殊能力（医疗模型）

- 思考链
- 证据锚定
- 文献引用（grounding）

来源：[platform.baichuan-ai.com/docs](https://platform.baichuan-ai.com/docs)。可靠度：高。

## 未找到（明确缺口，勿编造）

- 无订阅制编程套餐（仅按量计费）
- 无代码执行工具
- 无 MCP 支持
- 多模态能力在官方文档中未明确详述（Baichuan-Omni-1.5 信息来自第三方，可靠度中）
- 文档中的 Baichuan4-Air "合计价格"未明确是否包含输入+输出或仅输入