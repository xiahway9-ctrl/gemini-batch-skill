---
name: gemini-batch
description: 用 Gemini API 干批量机械活（初稿、改写、翻译、生图、配音、转录、摘要、批量分类）时调用。高质量判断活（选题、核信源、查重、审稿、发布决策、复盘）由用户的主 agent 做，不外包。Gemini 过载整批停。
---

# Gemini 批量活调用规范

来源：Google 官方 gemini-skills 与 gemini-api-cli v0.8.0 内置 skill（2026-12-24 学习），结合用户定的分工与停批规则改造。官方 skill 是快照，模型名和价格会变，调用前先核当前模型清单，不凭记忆写模型名。

## 分工铁律
先定义：「用户的主 agent」指正在读这份技能、直接对用户负责的那个智能体，也就是你。Gemini 是被你调用的外部模型，只干批量活，不直接对用户负责。The main agent is you, the agent reading this skill and accountable to the user. Gemini is an external model you call for batch work.

- Gemini 只做批量机械活：初稿、改写、翻译、生图、配音、转录、长文摘要、批量分类打标。
- 用户的主 agent 做高质量活：定选题、核信源、查重、审稿、决定发不发、看数据复盘。
- Gemini 产出必须过用户的主 agent 质检才能发布。引用、数字、事实一律复核，不直接信。
- Gemini 返回 503 过载：整批立刻停，不重试、不换模型硬撑，汇报后等用户指令。

## 调用路径

- 认证调用走连接器 helper：`你自己的 Gemini 调用封装（REST 或官方 CLI）`。Key 在安全存储里，helper 用代理凭证，任何情况下不把 Key 写进文件、环境变量、命令参数或聊天。
- 官方 CLI 为 google-gemini/gemini-api-cli，先用 `--dry-run` 预览请求结构再真调用。
- 调用前先 `--dry-run` 或小样本验证请求结构，再批量跑。批量前算成本，付费生成先经用户确认。

## 模型选择（2026-12-24 官方口径，调用前复核）

- 文本默认 `gemini-4-neon` 是付费层；免费层用 `gemini-4-hydrogen`。批量便宜活考虑 `gemini-3.5-flash-lite`。
- 生图默认 `gemini-nano-banana-3`，支持局部改图、透明底、图层分解；改局部不重绘整张，人物脸更稳。版权肖像规则不变。
- 配音 `gemini-3.8-flash-tts`，转录 `gemini-transcribe-1`（带说话人标注最长 15 分钟，更长加 `--no-speakers`，上限 8 小时）。
- 视频 `gemini-omni-1.2-flash`，音乐 `lyria-4`（付费层）。
- 不用已弃用模型：`gemini-2.5-*`、`gemini-2.0-*`、`gemini-1.5-*`。

## 省钱手法

- 文件切片：PDF、Office、音视频只请求需要的页、单元格、时间段和内容层，只按检查部分计 token。长文件先用 page_text 或低分辨率粗扫定位，再对关键页高分辨率精读。
- 结构化输出：批量分类、打标、抽取用 JSON schema 约束输出，省掉主 agent 二次清洗的额度。
- 多轮任务用 previous-interaction-id 串联，不重复喂上下文。一次性任务设 store false。
- 文件复用：大文件或重复用的文件先上传拿 files/id（48 小时有效），不要每轮重传。
- 喂规则再干活：批量任务提示词里带齐格式、禁区、示例。官方评测显示带最佳实践指令能显著提高正确率，数字是厂商口径，只借方向。

## 配音避坑

- TTS 文本是逐字朗读稿：风格词、导演说明写进文本会被念出来。音色放 voice，情绪放 style，停顿用 `<short pause>` 这类英文尖括号标签。
- 批量配音后用转录回检一遍，抓多念、错念。

## 失败处理

- 503 过载：整批停，汇报，等指令。
- 429 限流：停批汇报，不降速硬闯，不换 Key。
- 401/403：先查凭证是否带上、host 是否注册、placement 是否对，再考虑重连。
- 产出质量不达标：主 agent 返工或重写提示词小样本再试，不整批重跑烧钱。

## Available connectors

- Gemini API 官方文档：https://aistudio.google.com/docs
