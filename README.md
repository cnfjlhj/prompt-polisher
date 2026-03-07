# prompt-polisher

[中文] | [English](README.en.md)

这是一个从 [`ai-collab-playbook`](https://github.com/cnfjlhj/ai-collab-playbook) 里拆出来的独立 prompt 整理仓，聚焦一件事：
**把语音转写、碎碎念和粗糙任务说明，整理成更适合执行的结构化 prompt。**

它不是“万能提示词生成器”；它更适合那些原始输入确实很乱、需要先清洗和补齐关键信息的场景。

## 仓库内容

- [`SKILL.md`](SKILL.md)：主 workflow
- [`reference.md`](reference.md)：Anthropic / Claude 4.x 提示工程参考
- [`examples.md`](examples.md)：从脏输入到成品 prompt 的示例

## 适用场景

- 原始输入来自语音转写或临时口述
- 用户需求里夹着大量 filler words、自我修正和缺口
- 想先把 prompt 打磨清楚，再交给模型执行

## 推荐阅读顺序

1. 先看 [`SKILL.md`](SKILL.md)
2. 再看 [`examples.md`](examples.md)
3. 最后用 [`reference.md`](reference.md) 理解背后的设计原则

## 注意事项

- 它目前明显更偏 Claude 4.x / Opus 4.5 / Sonnet 4.5 这类工作流
- 好 prompt 的前提仍然是目标和边界足够清楚
- 预览和确认这一步本身就是 workflow 的一部分，不建议跳过

## 关联主仓

- 主仓首页：<https://github.com/cnfjlhj/ai-collab-playbook>
