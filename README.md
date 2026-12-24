# awesome-free-ai-api

## 免费 AI API 与免费额度汇总

整理真正能用的免费 AI API、免费额度和便宜付费单价，适合本地 Agent、定时脚本和个人项目先零成本跑通，再决定要不要付费。

> 数字核实时间：2026-12-25。各平台免费名单、限流和价格随时可能调整，接入或付款前请以官方控制台当天显示为准。

博客主页：https://blog.8ooc.cn/

## 精选入口（2026-12-25 更新）

- [You.com 注册送 100 美元：搜索 API 够搜 2 万次](https://blog.8ooc.cn/posts/you-com-search-api-free-100/)：新用户 100 美元额度核实、能搜多少次、到期与避坑。
- [AI 免费额度全表：按周期看 90+ 条免费额度](https://blog.8ooc.cn/posts/free-credits-by-cycle/)：一次性、每日、每月额度分开看，先薅长期可用的。
- [学生 / 教师 / 非营利 AI 免费优惠汇总](https://blog.8ooc.cn/posts/ai-student-teacher-nonprofit-free/)：GitHub 学生包、JetBrains、Notion、Figma 等身份优惠入口。

## 智谱 GLM：6 款模型 API 标免费

- 智谱开放平台定价页上 6 款 GLM 模型输入、输出单价都直接标「免费」（2026-12-21 核实）。
- 首选 GLM-4.7-Flash：200K 上下文，能对话、能写代码。
- 另有 GLM-Z1-Flash（推理）、GLM-4.6V-Flash（看图看视频）等；CogView-3-Flash 生图、CogVideoX-Flash 生视频同样标免费。
- 官方未公布每天次数上限，限制主要是并发；定价页未写截止日期，但名单随时可能调整。
- 注意：GLM-4.7-FlashX 不是免费的，输入 0.5 元、输出 3 元 / 百万 token，模型名多一个字母就开始扣费。

完整名单和避坑：https://blog.8ooc.cn/posts/glm-free-api/

## DeepSeek：API 不免费，但付费单价低

- DeepSeek 聊天端免费，API 按量预付，没有永久免费额度（2026-12-21 核实）。
- DeepSeek Flash 非峰时：输入 1 元、输出 4 元 / 百万 token，缓存命中输入 0.02 元；峰时翻倍。
- DeepSeek V4-Pro 非峰时：输入 4.5 元、输出 13.5 元 / 百万 token。
- 适合做本地 Agent 的付费主力线：先用免费档跑轻活，复杂任务再切 DeepSeek。

成本细算：https://blog.8ooc.cn/posts/deepseek-api-cost-guide/

## Keenable 搜索 API：每月 10 万次免费

- 免 key 就能调用，适合先验证 Agent 联网搜索链路（2026-12-21 核实）。
- 注册拿 key 后每月 10 万次免费、免绑卡；速率约 10 次/秒。
- 免 key 模式按 IP 小时限流，次数官方未公布。
- 适合 Agent 联网搜索、选题监控和定时抓取类轻任务。

实测与接入：https://blog.8ooc.cn/posts/keenable-search-api-free/

## OpenRouter：:free 模型 0 美元

- 带 `:free` 后缀的模型 0 美元 / token（2026-12-21 核实）。
- 限流：每分钟 20 次；未购买过额度每天 50 次，累计买满 10 美元后每天 1000 次。
- 按历史购买总额算档位，花掉余额不掉档。
- 适合试大模型、做备线；高频生产任务要注意每日次数上限。

横向对比（含 OpenRouter）：https://blog.8ooc.cn/posts/cheap-api-price-summary/

## 更多免费额度：先薅 0 元，再谈付费

- Gemini API：Flash 每天约 20 次、Flash-Lite 每天 500 次、Gemma 每天 14400 次（2026-12-21 核实）。
- Groq：主力模型每天 20 万 token、每分钟 8000 token，不用绑卡。
- 硅基流动：一批 0 元模型覆盖对话、向量、重排、生图、语音，适合把 RAG 链路零元跑通。
- 排序思路：先看免费额度是否长期可用，再看主力模型综合单价，最后看缓存价和最低充值门槛。

免费额度排行：https://blog.8ooc.cn/posts/ai-free-quota-ranking/

便宜 API 全平台价格汇总：https://blog.8ooc.cn/posts/cheap-api-price-summary/

## 说明

本仓库只做公开信息汇总，不提供 API Key、不代充、不接码。所有价格与额度均为 2026-12-25 核实口径（单项历史核实日期见各条标注），后续变化以各平台官方页面为准。更多实测见博客：https://blog.8ooc.cn/
