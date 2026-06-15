# 星火 Spark（科大讯飞）— 原始数据

- 来源：agent 用 web_reader MCP 读取讯飞开放平台官方文档（2026-06-14）+ 量子位 2026-02-11 报道
- 检索日期：2026-06-14
- 说明：首次搜索遇 503；用 web_reader MCP 读官方文档补全。数据均来自官方原文。

## 重要澄清：产品线结构

讯飞星火有两条产品线：

1. **Spark 4.0 Ultra**（API 版本档位，model id `4.0Ultra`）—— 常规推理，对应 C 端"星火 V4.0 / 4.0 Turbo"。官方称"最强大的星火非思考大模型"。参数量官方未公开。
2. **星火 X2**（深度推理模型，MoE 293B，2026-02-11 发布）—— 完全基于国产算力，AIME 95.7 / MMLU Pro 87.3。

> "Spark 4.0 Ultra" 不是独立新模型，是 API 档位名（与 Lite/Pro/Max 并列 6 个版本之一）。Ultra 已升级为 X1.5 快思考模式。

来源：[HTTP 调用文档](https://www.xfyun.cn/doc/spark/HTTP%E8%B0%83%E7%94%A8%E6%96%87%E6%A1%A3.html)、[量子位](https://www.qbitai.com/2026/02/378796.html)

## 计费/套餐（原始）

### 编程订阅套餐：讯飞星辰 MaaS · Astron Token Plan（关键）

面向企业/团队包月，**兼容 Claude Code / Cursor / Cline(OpenClaw) / OpenCode**。

- **OpenAI 协议端点**：`https://maas-token-api.cn-huabei-1.xf-yun.com/v2`
- **Anthropic 协议端点**：`https://maas-token-api.cn-huabei-1.xf-yun.com/anthropic`（→ Claude Code 直接可用）
- **套餐（2026-06 限时活动，至 7 月 2 日）**：

| 成员类型 | 原价（元/成员/月）| 月积分 | 活动价 |
|---|---|---|---|
| 标准 | 200 | 20,000 | 8 折 160 元 |
| 高级 | 600 | 60,000 | 7 折 420 元 |
| 尊享 | 2,000 | 200,000 | 6 折 1,200 元 |

- 错峰优惠：工作日非 08-22 时段、周末全天，积分 ×0.8
- 附赠：AstronClaw 基础版月度会员（168 元）+ 讯飞 Skills（超拟人 TTS、声音复刻、OCR、图片理解、翻译）
- 来源：[Token Plan 文档](https://www.xfyun.cn/doc/spark/TokenPlan.html)。可靠度：高（官方原文）

### API 按 Token 计价（常规推理，后付费）

- 计费 = 输入+输出 token × 单价；1 token ≈ 1.5 中文汉字 / 0.8 英文单词；每小时出账
- **Lite：永久免费，无限量 token**
- Ultra / Max / Pro：均有免费额度，超出按量付费（具体单价以实际购买页为准）
- 速率：统一**并发 20 路**；TPM 受套餐限制
- 来源：[计费说明](https://www.xfyun.cn/doc/spark/BillingDescription.html)。可靠度：高

### C 端会员

- 星火 App / SparkDesk 客户端有个人会员体系（开发团队超 700 万，安卓下载量超 2 亿）
- 详细 C 端会员档位官网未明确列出

## 主力模型（原始）

### Spark 4.0 Ultra（常规推理，API 档位）

- **参数量：官方未公开**（网传"万亿"指与华为联合的"飞星一号"训练平台支持上限，非模型本身）
- **定位**（官方原文）："最强大的星火非思考大模型"；对应 C 端 2024-06 V4.0 与 2024-10 4.0 Turbo（数学/代码对标 GPT-4o）
- **当前状态**：Ultra 已升级 X1.5 快思考模式；Max 套餐 2026-03-10 下线并入 Ultra
- 来源：[HTTP 文档](https://www.xfyun.cn/doc/spark/HTTP%E8%B0%83%E7%94%A8%E6%96%87%E6%A1%A3.html)。可靠度：高

### 星火 X2（深度推理，2026-02）

- **架构**：MoE 稀疏，**293B 参数**，完全基于**国产算力**（国内唯一）
- **性能**：AIME 2025: 95.7（仅次于 GPT-5.2）；MMLU Pro: 87.3（国产夺冠）；推理性能较 X1.5 提升 50%
- **星火 X2 Thinking**：推理模式
- 来源：[量子位](https://www.qbitai.com/2026/02/378796.html)、[X2 HTTP 文档](https://www.xfyun.cn/doc/spark/X1http.html)。可靠度：中高

## 多模态（原始）

讯飞多模态**分散在多产品线**，非单一 API：

### 输入

- **图像理解**：独立 API（图像理解_http/WebSocket 协议）+ Token Plan 附赠"图片理解"Skill；C 端支持图片问答、文档问答
- **语音/视频**：C 端 SparkDesk 支持**语音通话、视频通话**（语音实时同传是讯飞强项）

### 生成

- **图像生成**：独立 WebAPI（图片生成_WebAPI）；C 端内置图像/PPT 生成
- **语音合成**：讯飞智作 peiyin.xunfei.cn（超拟人 TTS、声音复刻、情绪模拟）
- **视频生成**：讯飞绘镜 typemovie.art（文本→脚本/分镜→短视频）

### 统一入口

- 星火多模态对话支持"文档问答 + 图片问答 + 语音/视频通话"
- 来源：[文档中心](https://www.xfyun.cn/doc/)。可靠度：中高（能力存在确定；格式/时长上限未明确）

## 编程工具 / Agent（原始）

**全部兼容**（Token Plan 核心卖点）：

| 工具 | 接入方式 |
|---|---|
| **Claude Code** | Anthropic 协议：`ANTHROPIC_BASE_URL=.../anthropic` + `ANTHROPIC_AUTH_TOKEN`（官方给 settings.json 模板）|
| **Cursor** | OpenAI 兼容：`Override OpenAI Base URL=.../v2` |
| **Cline / OpenClaw** | OpenAI 兼容（openclaw.json 模板）|
| **OpenCode** | `@ai-sdk/openai-compatible` provider |
| **Roo Code** | 文档未单独点名，走 OpenAI 兼容端点即可 |

- 常规 API（非 Token Plan）也兼容 OpenAI SDK：`base_url=https://spark-api-open.xf-yun.com/v1/`，model=`4.0Ultra`
- X2 深度推理：`base_url=.../x2/`，model=`spark-x`
- **注意**：Anthropic 兼容端点**仅 Token Plan 提供**；常规推理 API 只有 OpenAI 协议
- 来源：[Token Plan 文档](https://www.xfyun.cn/doc/spark/TokenPlan.html)。可靠度：高（官方配置模板）

## 长上下文（原始）

### 单模型档位（最大 128K）

| 版本 | 最大输入 | 最大输出 |
|---|---|---|
| Ultra | 32K | 32K |
| Max / Max-32K | 8K / 32K | 8K / 8K |
| Pro / **Pro-128K** | 8K / **128K** | 8K / 4K |
| Lite | 8K | 4K |
| **Spark-X2（深度推理）** | **64K** | **128K** |
| Spark-X1.5 | — | 64K |

### Token Plan 平台层

- Spark X2 标称 **192K**，Spark-X2-Flash **256K**（聚合平台，可调第三方如 DeepSeek-V4-Pro 1M）
- 来源：[HTTP 文档](https://www.xfyun.cn/doc/spark/HTTP%E8%B0%83%E7%94%A8%E6%96%87%E6%A1%A3.html)、[X2 文档](https://www.xfyun.cn/doc/spark/X1http.html)。可靠度：高

## 工具 / MCP（原始）

- **联网搜索（web_search）**：内置工具，仅 Ultra/Max/Pro 支持；`search_mode` 支持 `normal`（省 token）和 `deep`（引用全文）；可返回信源（仅 Ultra/Max）。X2 也支持。X1 默认关闭
- **Function Call**：仅 Max/Ultra（HTTP 协议）；X2 支持
- **代码执行**：星辰 Agent 平台提供"代码执行"MCP 工具
- **MCP**：
  - 星辰 Agent 平台（agent.xfyun.cn）支持 MCP Server 类官方工具：**高德地图、B 站视频搜索、联网搜索、代码执行、结构化数据处理**
  - 独立 MCP 工具广场：mcp.xfyun.cn/pages/square（Word/PPT 生成等）
  - 限制：MCP 暂不能在平台内"新建插件"封装（协议不同）
- **次数/速率**：常规 API 并发 20 路；Token Plan 按 TPM（标准 200w / 高级 300w / 尊享 500w tokens/min）
- 来源：[HTTP 文档](https://www.xfyun.cn/doc/spark/HTTP%E8%B0%83%E7%94%A8%E6%96%87%E6%A1%A3.html)、[Agent 指南](https://www.xfyun.cn/doc/spark/Agent03-%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97.html)。可靠度：高

## 垂直领域（讯飞核心"1+N"战略）

- **医疗**：星火医疗大模型（领先 GPT-5.2），通过上海医疗大模型评测；C 端"讯飞晓医"APP
- **教育**：AI 学习机（错因贯穿个性化学习、步骤级批改）
- **汽车**：智能座舱交互系统（模糊意图理解）
- **智能体**：星辰 Agent 平台
- 来源：[量子位](https://www.qbitai.com/2026/02/378796.html)。可靠度：高

## 未找到（明确缺口）

- Spark 4.0 Ultra 精确参数量（官方未公开）
- C 端会员详细档位
- 多模态具体支持的图像格式/视频时长上限
