# 你好，我在研究怎么和 AI 一起把软件做好。
## I explore how people and AI can build better software together.

做本地 AI 助手时，我问它“苹果和香蕉你选哪个？”，它却要我先打开屏幕观察。

I asked my local AI assistant, “Apples or bananas?” It asked for permission to see my screen.

从那以后，AI 说“修好了”，我都会追问，**换个说法还管用吗？原本好用的地方呢？**

Now when an AI says “fixed,” I ask, **does it still work if I rephrase the question? What about the features that worked before?**

| 你想做什么 · Your goal | 从这里开始 · Start here |
| --- | --- |
| 让一个 AI 排查、修复和验证<br>Debug and verify with one AI | [人机协作与工程验收 · Evidence-Led Engineering](https://github.com/3048213527-collab/evidence-led-engineering)<br>[中文提示词](https://github.com/3048213527-collab/evidence-led-engineering/blob/main/PROMPT.md) · [English prompt](https://github.com/3048213527-collab/evidence-led-engineering/blob/main/PROMPT.en.md) |
| 用第二个对话独立检查<br>Review a build in a second chat | [双 Codex 交叉验收 · Dual Codex Review](https://github.com/3048213527-collab/dual-codex-review)<br>[漏单案例](https://github.com/3048213527-collab/dual-codex-review/blob/main/docs/EXAMPLE.md) · [Missed order example](https://github.com/3048213527-collab/dual-codex-review/blob/main/docs/EXAMPLE.en.md) |

## [小云宝更新日志 · Rainbow Dash Engineering Journal](journal/README.md)

记录本地 AI 助手的真实故障、修正和真人体验。每篇附一个可复验的例子。

Bilingual field notes on failures, fixes and hands-on testing of a local AI assistant. Each entry includes a check you can try.

### 我关心的三个问题 · Three questions I ask

- **能复现吗？** 留下一个真实失败的例子，再换个问法试试。<br>**Can we reproduce it?** Keep a real failure and try a paraphrase.
- **改坏了什么？** 给原来正常的功能也留一个测试。<br>**What broke?** Keep a test for a feature that worked before.
- **还值得再跑一轮吗？** 先说清哪种结果会改变决定。<br>**Is another run worth it?** Say which result would change the decision.
