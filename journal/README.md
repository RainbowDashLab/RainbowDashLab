# 小云宝更新日志 · Rainbow Dash Engineering Journal

[返回主页 · Profile](../README.md) · [验收方法与示例 · Testing guide](field-guide.md)

从一次失败出发，记录当时看到了什么、改了什么，以及哪些结论还要人来验证。按北京时间归档，只标有证据的时间。每篇选取当天一个重点，首次整理为历史回顾。

Each entry starts with a failure, follows the correction and identifies what still needs a human check. Dates use UTC+8. Times appear only where recorded. The initial entries are retrospective highlights.

| 日期 · Date | 复盘 · Field notes | 状态 · Status |
| --- | --- | --- |
| 2026-12-22 | [日期答对了，为什么还要核对原文？](2026-12-22.md)<br>Why ask readers to check the source when the dates were right? | 22:11 北京时间 · 已安装，简答显示待改进<br>22:11 UTC+8 · Installed, concise answers still need work |
| 2026-12-21 | [资料只有一行，引用却指向第二行](2026-12-21.md)<br>A one-line source with a citation to line two | 00:12 北京时间 · 已安装，日常体验待验收<br>00:12 UTC+8 · Installed, everyday use still needs review |
| 2026-12-20 | [曲线画出来了，标题却读不懂](2026-12-20.md)<br>The curve appeared, but the title was unreadable | 20:59 北京时间 · 已安装，中文显示待复验<br>20:59 UTC+8 · Installed, Chinese labels need another check |
| 2026-12-19 | [改写通知，周四变成了周日](2026-12-19.md)<br>Thursday became Sunday in a rewrite | 23:51 北京时间 · 实测未通过<br>23:51 UTC+8 · Live test failed |
| 2026-12-18 | [点了停止，计算什么时候停？](2026-12-18.md)<br>When does computation actually stop? | 受控实验 · 设备停算时间未知<br>Controlled test · Device stop time unknown |
| 2026-12-17 | [失败发生在测试工具里](2026-12-17.md)<br>The test harness failed first | 测试工具修正 · 保留首次失败<br>Harness corrected · First failure retained |
| 2026-12-16 | [第一句听着正常，连读才暴露问题](2026-12-16.md)<br>The first sentence sounded fine | 正式更新 · 听感待续验<br>Installed · Listening review continues |
| 2026-12-15 | [200 道回归题全过，用户还是找不到入口](2026-12-15.md)<br>200 regression cases passed. The controls were still confusing. | 真人反馈 · 交互整改<br>User feedback · Interaction revisions |
| 2026-12-14 | [问视频里的人说了什么，画面去哪了？](2026-12-14.md)<br>A question about speech lost the picture | 研发修订 · 体验仍有缺口<br>Development fix · Usability gaps |
| 2026-12-13 | [文件大小没变，内容却换了](2026-12-13.md)<br>Same size, different contents | 隔离发现 · 候选修订<br>Isolated finding · Candidate revised |
| 2026-12-12 | [能打开的 JPEG，为什么助手拒收？](2026-12-12.md)<br>Why reject a readable JPEG? | 输入修复 · 用户复测<br>Input fix · User retest |

## 早期沿革 · Earlier milestones

早期留存版本包括 V0.5 启动器和 V0.8–V0.12 桌面版。可见变化包括工作区、维护和全屏支持。没有可靠发布日期的版本仅列顺序。12 月 12 日是本次查到的首个可核实日期。

Surviving versions include the V0.5 launcher and V0.8–V0.12 desktop builds. The snapshots show changes to workspace, maintenance and full-screen support. Exact release dates remain unknown. December 12 is the first verified date in the records reviewed.

## 阅读说明 · Evidence guide

依据版本记录、交接时间线、隔离测试和使用反馈整理。测试建议与已执行结果分开写。后续发现错误时在原条目追加带日期的勘误。这里仅公开复盘，源码与原始资料保留在本地。

These notes draw on version records, handoff timelines, isolated tests and user feedback. Proposed checks are separate from observed results. Corrections are dated on the original entry. Source code and raw evidence stay private.
