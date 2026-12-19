# 从故障到验收 · From bug report to verification

[返回日志 · Journal](README.md)

## 一次误判 · A routing error

我问本地助手“苹果和香蕉你选哪个？”，它却要求我先打开屏幕观察。测试发现，“选哪”也会出现在普通对话里。要验证修复，得同时检查两种情况。

I asked my local assistant to choose between apples and bananas. It asked for screen access. The same phrase can appear in a casual question or a request for help with an interface. A useful test covers both.

- **日常选择**　“这两本书你选哪本？”应直接回答。<br>**Everyday choice**　“Which of these two books would you pick?” The assistant should answer directly.
- **界面求助**　“看一下我屏幕上的安装窗口，该点哪个按钮？”没有画面时应先请求用户分享。<br>**On-screen help**　“Which button should I click in the installer on my screen?” If the screen is unavailable, the assistant should ask the user to share it.

## 工具与示例 · Tools and examples

| 你想做什么 · Your goal | 从这里开始 · Start here |
| --- | --- |
| 让一个 AI 排查、修复和验证<br>Debug and verify with one AI | [人机协作与工程验收 · Evidence-Led Engineering](https://github.com/RainbowDashLab/evidence-led-engineering)<br>[中文提示词](https://github.com/RainbowDashLab/evidence-led-engineering/blob/main/PROMPT.md) · [English prompt](https://github.com/RainbowDashLab/evidence-led-engineering/blob/main/PROMPT.en.md) |
| 用第二个对话独立检查<br>Review a build in a second chat | [双 Codex 交叉验收 · Dual Codex Review](https://github.com/RainbowDashLab/dual-codex-review)<br>[漏单案例](https://github.com/RainbowDashLab/dual-codex-review/blob/main/docs/EXAMPLE.md) · [Missed order example](https://github.com/RainbowDashLab/dual-codex-review/blob/main/docs/EXAMPLE.en.md) |

## 我关心的三个问题 · Three questions I ask

- **能复现吗？** 留下一个真实失败的例子，再换个问法试试。<br>**Can we reproduce it?** Keep a real failure and try a paraphrase.
- **改坏了什么？** 给原来正常的功能也留一个测试。<br>**What broke?** Keep a test for a feature that worked before.
- **还值得再跑一轮吗？** 先说清哪种结果会改变决定。<br>**Is another run worth it?** Say which result would change the decision.
