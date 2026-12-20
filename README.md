<p align="center">
  <a href="https://mentorai.top/?practice=daily"><img width="100%" src="./assets/linear-ruankao.png" alt="Linear 软考 · 系统架构设计师免费在线刷题，点击开始每日练习"></a>
</p>

<p align="center">
  <strong><a href="https://mentorai.top/?practice=daily">每日 15 题 →</a></strong>　·　<a href="https://mentorai.top/chapters/">章节练习</a> · <a href="https://mentorai.top/calculation">计算专项</a> · <a href="https://mentorai.top/">首页</a>
</p>

**Linear 软考** 是为软考高级「系统架构设计师」考生做的免费练习网站。免登录，无广告。按教材小节刷题，提交后看解析。碰到计算题，改个参数就能看到结果。

<!-- linear:status -->
**1,140** 道选择题　·　**3** 道案例　·　[v0.36.1](https://mentorai.top/)
<!-- /linear:status -->

## 流水线试算，6 件要多久？

三道工序分别要 **2、5、3 毫秒**，每道工序做完一件就可以接下一件。从空流水线开始，做完 4 件需要 25 毫秒。换成 **6 件** 呢？

[![流水线参数试算，点击打开网站，把件数从 4 改成 6](./assets/pipeline.png)](https://mentorai.top/calculation?model=pipeline)

**[打开流水线试算 →](https://mentorai.top/calculation?model=pipeline)**　点「参数试算」，选「逐段交接」，把件数改成 `6`。

<details>
<summary>先心算，再展开看答案</summary>

**35 毫秒。** 第一件要依次走完三道工序，花掉 2 + 5 + 3 = 10 毫秒。之后三道工序同时工作，最慢的工序每 5 毫秒完成一件。剩下 5 件还要 25 毫秒。

如果每段都必须等到统一的时钟节拍才能交接，结果又会不同。在同一张公式卡里切换到「统一时钟」，就能对比这两种条件。

</details>

[计算专项](https://mentorai.top/calculation) 把 **71 道关联题** 按 **22 个模型** 整理成四类，涵盖处理器与存储、通信与编码、系统与可靠性、项目与软件度量。点「关联练习」可以只刷一个模型，也可以全站混练 10 题。

**算错了，怎么找到用错的公式？** 做题时点「查看公式提示」，提交后点「查看公式卡」，就能对照这道题的条件检查计算步骤。本轮小结会优先列出错题用到的公式。

## 选择题练判断，案例题练表达

| [章节练习](https://mentorai.top/?chapter=01) | [案例专项](https://mentorai.top/) |
| :--- | :--- |
| [![第一章的三个练习小节](./assets/chapter-practice.png)](https://mentorai.top/?chapter=01) | [![案例交卷前可按小问查看填写进度，返回补答](./assets/case-practice.png)](https://mentorai.top/) |
| 「逐题精讲」解释判断依据，部分题目逐项分析干扰项。切到「连续作答」，用数字键 `1`–`4` 选答案。想再核对一遍，可以关掉「自动提交并切题」。 | 从首页选「案例专项」。交卷前可跳回漏答小问，交卷后逐项对照参考要点，标出「待巩固」。 |

三道案例分别练习门诊预约平台的**质量属性**、商品服务的 **Redis 高可用与缓存**、共享设备借用平台的**对象协作**。

**学习记录保存在哪里？**　访客记录保存在当前浏览器。登录后可跨设备同步选择题进度、错题和收藏。案例可以免登录交卷并自查，访客答卷请在原浏览器查看。离开页面前，留意草稿旁的「已保存至本机」「待同步」或「已同步」。

## 按教材进度选一章

章节顺序对应《系统架构设计师教程》第 2 版。点击章名，直接进入对应的练习目录。

| 章节 | 可以从这些考点开始 |
| :--- | :--- |
| [01　绪论](https://mentorai.top/?chapter=01) | 系统架构、架构设计师职责 |
| [02　计算机系统基础知识](https://mentorai.top/?chapter=02) | 流水线、Cache、操作系统、网络 |
| [03　信息系统基础知识](https://mentorai.top/?chapter=03) | 业务处理系统、决策支持系统、ERP |
| [04　信息安全技术基础知识](https://mentorai.top/?chapter=04) | 访问控制、认证、数字签名 |
| [05　软件工程基础知识](https://mentorai.top/?chapter=05) | 需求工程、软件测试、项目管理 |
| [06　数据库设计基础知识](https://mentorai.top/?chapter=06) | 关系模型、数据库设计、NoSQL |
| [07　系统架构设计基础知识](https://mentorai.top/?chapter=07) | 架构风格、架构复用、特定领域架构 |

## 最近更新

- **2026-12-20 · [计算题查公式](https://mentorai.top/calculation)**　做题时看提示，交卷后按错题查公式。搜「缓存」或「Cache」都能找到相关考点。
- **2026-12-17 · 案例复盘**　交卷前按小问查漏，交卷后可只看未作答项，或集中回看标记为「待巩固」的内容。
- **2026-12-12 · [计算专项](https://mentorai.top/calculation)**　从公式和例题出发，试算参数，再做同类练习。

---

**发现题目有误？** 在练习页点「题目纠错」，系统会附上题号和题版。网站使用问题和功能建议可以直接[联系站长](https://mentorai.top/?contact=1)。

如果这儿的解析帮你弄懂了一道题，欢迎点亮右上角的 **★ Star**，也可以把 [mentorai.top](https://mentorai.top/) 分享给一起备考的朋友。

<sub>这里是 Linear 软考的产品介绍仓库，网站业务源码不在此仓库中。</sub>

<p align="center"><strong><a href="https://mentorai.top/?practice=daily">开始今天的练习 →</a></strong></p>
