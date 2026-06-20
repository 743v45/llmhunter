# 星火 Spark（科大讯飞）— 对比与换算

- 数据来源：[raw.md](raw.md)（web_reader 读讯飞开放平台官方文档，2026-06-14；§8 tvly 补全 2026-06-19）
- 最后更新：2026-06-19

## 1. 基本信息

- 厂商：科大讯飞
- 主力模型：**Spark 4.0 Ultra**（API 档位，常规推理，参数未公开）/ **星火 X2**（深度推理，MoE 293B，国产算力）
- 计费模式：**订阅制编程**（Astron Token Plan）+ API 按量 + C 端会员
- 定位：垂直领域佼佼者（语音同传、医疗、教育、汽车），"1+N"战略

> ⚠️ 重要：星火**有编程订阅套餐**（Astron Token Plan），不是纯 API。归"订阅制编程"类。

## 2. 原始额度结构

### Astron Token Plan（编程订阅，2026-06 限时活动至 7-02）

| 成员类型 | 原价（元/月）| 月积分 | 活动价 |
|---|---|---|---|
| 标准 | 200 | 20,000 | 8 折 160 |
| 高级 | 600 | 60,000 | 7 折 420 |
| 尊享 | 2,000 | 200,000 | 6 折 1,200 |

- 错峰 ×0.8；附赠 AstronClaw + 讯飞 Skills
- 来源：[raw.md](raw.md#计费套餐原始)

### API 按 Token

- Lite：永久免费，无限量
- Ultra/Max/Pro：免费额度 + 超出按量；并发 20 路

## 3. 归一化月度上限

### ⚠️ 积分制，无法精确归一化

Astron Token Plan 是"月积分"制（非"月 token"）。积分与 token 换算官方未明确。标准档 20,000 积分/月。

> 需明确积分-token 映射才能归一化为"亿 token/月"。`⚠️ 待补`

## 4. 多模态能力矩阵

| 能力 | 支持 | 备注 |
|------|------|------|
| 图像输入 | ✓ | 图像理解 API + 图片理解 Skill |
| 视频输入 | ✓ | C 端 SparkDesk 视频通话 |
| 音频输入 | ✓ | 语音实时同传（讯飞强项） |
| 图像生成 | ✓ | 图片生成 WebAPI |
| 语音生成 | ✓ | 讯飞智作（超拟人 TTS、声音复刻） |
| 视频生成 | ✓ | 讯飞绘镜（文本→短视频） |

> 多模态**全有**，但分散在多产品线（非单一 API）。可靠度：中高。

## 5. 编程工具 / Agent

| 客户端 | 支持 |
|--------|------|
| Claude Code | ✓（Anthropic 协议端点 `.../anthropic`，官方给 settings.json 模板） |
| Cursor | ✓（OpenAI 兼容 `.../v2`） |
| Cline / OpenClaw | ✓（OpenAI 兼容） |
| OpenCode | ✓（@ai-sdk/openai-compatible） |
| Roo Code | ✓（OpenAI 兼容端点，未单独点名） |

- **Anthropic 兼容端点仅 Token Plan 提供**；常规 API 只有 OpenAI 协议
- 并发：常规 API 20 路；Token Plan 按 TPM（200w/300w/500w tokens/min）

来源：[raw.md](raw.md#编程工具--agent原始)。可靠度：高（官方配置模板）

## 6. 长上下文

- 单模型最大：**128K**（Pro-128K，输入 128K/输出 4K）
- Spark-X2：输入 64K / 输出 128K
- Token Plan 平台层：Spark-X2-Flash 标称 **256K**（可调第三方 1M）

## 7. 工具 / MCP

| 项目 | 支持 |
|------|------|
| 联网搜索 | ✓（web_search，Ultra/Max/Pro + X2；normal/deep 模式） |
| Function Call | ✓（Max/Ultra + X2） |
| 代码执行 | ✓（星辰 Agent 平台 MCP 工具） |
| MCP | ✓（星辰 Agent 平台：高德/B站/联网/代码执行；独立广场 mcp.xfyun.cn） |

> MCP 支持丰富（星辰 Agent 平台）。限制：平台内不能新建插件封装 MCP。

## 8. 模型规格

| 模型 | 架构 | 总参数 | 激活参数 | 发布 | 备注 |
|------|------|--------|----------|------|------|
| **星火 X2** | MoE（稀疏） | **293B** | 未公开 | 2026-02-11 | 深度推理旗舰；**全国产算力（华为昇腾）**训练，单台昇腾服务器可跑（量化）；对标 GPT-5.2/Gemini 3 Pro |
| Spark 4.0 Ultra | 未公开 | 未公开 | 未公开 | 2024 | API 常规推理旗舰；参数官方从未披露 |
| Spark-X2-Flash | MoE | 293B（同底座） | 未公开 | 2026 | Token Plan 平台层，标称 256K |

> X2 数据来源：[稀土掘金 2026-02](https://juejin.cn)、[机器之心 zhidx](https://m.zhidx.com)、[证券时报 2026-02-11](https://www.stcn.com)。可靠度：✅ 高（多源一致 293B MoE）。**Spark 4.0 Ultra 官方始终未公开参数**（INDEX.md 旧表亦标注此缺口）。X2 激活参数官方未披露。
