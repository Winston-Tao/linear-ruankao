<p align="center">
  <a href="https://mentorai.top/?practice=daily"><img width="100%" src="./assets/linear-ruankao.png" alt="Linear 软考 · 系统架构设计师免费在线刷题，点击开始每日练习"></a>
</p>

<p align="center">
  <strong><a href="https://mentorai.top/?practice=daily">每日 15 题 →</a></strong>　·　<a href="https://mentorai.top/chapters/">章节练习</a> · <a href="https://mentorai.top/calculation">计算专项</a> · <a href="https://mentorai.top/">首页</a>
</p>

**Linear 软考** 是为软考高级「系统架构设计师」考生做的免费练习网站。免登录，无广告。按教材小节刷题，提交后看解析。碰到计算题，改个参数就能看到结果。

<!-- linear:status -->
**1,160** 道选择题　·　**3** 道案例　·　[v0.37.3](https://mentorai.top/)
<!-- /linear:status -->

## 流水线试算，6 件要多久？

三道工序分别要 **2、5、3 毫秒**，每道工序做完一件就可以接下一件。从空流水线开始，做完 4 件需要 25 毫秒。换成 **6 件** 呢？

[![流水线参数试算，点击打开网站，把件数从 4 改成 6](./assets/pipeline.png)](https://mentorai.top/calculation?model=pipeline)

**[打开流水线试算 →](https://mentorai.top/calculation?model=pipeline)**　点「参数试算」，选「逐段交接」，把件数改成 `6`。

<details>
<summary>先心算，再展开看答案</summary>

**35 毫秒。** 第一件要依次走完三道工序，花掉 2 + 5 + 3 = 10 毫秒。之后三道工序同时工作，最慢的工序每 5 毫秒完成一件。剩下 5 件还要 25 毫秒。

切到「统一时钟」，把节拍开销留在 0。每道工序都占一个 5 毫秒的节拍，第一件占 3 拍，余下 5 件再用 5 拍，合计 **40 毫秒**。两次试算相差的 5 毫秒，正是第一件从 10 毫秒变为 15 毫秒多出的时间。

</details>

[计算专项](https://mentorai.top/calculation) 收录 **91 道关联题**，按 **22 个模型** 整理，其中 **18 个**可以改参数试算。选「关联练习」专练一个模型，或点「专题混练」把同一专题的题放在一起练。

**算错了，怎么找到用错的公式？** 做题时点「查看公式提示」，提交后点「查看公式卡」，就能对照这道题的条件检查计算步骤。本轮小结会优先列出错题用到的公式。

**把占用一半时间的步骤提速到 3 倍，总耗时能减半吗？** 打开 [CPU 整体加速比](https://mentorai.top/calculation?model=cpu)，点「参数试算」，把可改进用时设为 50%，局部加速倍数设为 3。原来用 6 秒的任务，3 秒不变，另 3 秒缩短到 1 秒，总共用 4 秒，整体加速比是 **1.5**。换一组参数，再去「关联练习」试一题。

**试试运筹速算。** 在[决策矩阵](https://mentorai.top/calculation?model=decision)中改一改收益，看看乐观准则和最小后悔值法会不会选中同一个方案。在[二维线性规划](https://mentorai.top/calculation?model=linear)中改一条约束，观察可行域和最优解怎么变。

<details>
<summary>展开看二维线性规划的试算图（深色模式）</summary>

[![阴影为可行域，顶点 (2, 2) 处的目标值为 10](./assets/linear-programming.png)](https://mentorai.top/calculation?model=linear)

</details>

## 选择题练判断，案例题练表达

| [章节练习](https://mentorai.top/?chapter=01) | [案例专项](https://mentorai.top/) |
| :--- | :--- |
| [![第一章的三个练习小节](./assets/chapter-practice.png)](https://mentorai.top/?chapter=01) | [![案例交卷前可按小问查看填写进度，返回补答](./assets/case-practice.png)](https://mentorai.top/) |
| 「逐题精讲」可对照所选项和正确项，部分题目还会逐项分析干扰项。「连续作答」用数字键 `1`–`4` 选答案。在已答题上切回精讲，确认后才会显示解析。 | 手机作答时，点「材料摘要」回看关键条件。交卷后对照采分点勾出漏写的内容，点漏项汇总回到对应小问。 |

三道案例分别练习门诊预约平台的**质量属性**、商品服务的 **Redis 高可用与缓存**、共享设备借用平台的**对象协作**。

晚间练习时，可在顶栏「外观」中选择浅色、深色或跟随系统。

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

- **2026-12-22 · [看例题、改参数、做关联题](https://mentorai.top/calculation?model=cache)**　在计算专项搜索「缓存」，选中 Cache 模型去做题。返回时搜索词和模型都会保留，方便对照公式找错因。
- **2026-12-20 · [计算专项新增 20 题](https://mentorai.top/calculation)**　可调参数的模型从 8 个增至 18 个。案例交卷后可逐点查漏，夜间练习可切换深色模式。
- **2026-12-20 · [计算题查公式](https://mentorai.top/calculation)**　做题时看提示，交卷后按错题查公式。搜「缓存」或「Cache」都能找到相关考点。

---

**发现题目有误？** 在练习页点「题目纠错」，系统会附上题号和题版。网站使用问题和功能建议可以直接[联系站长](https://mentorai.top/?contact=1)。

如果这儿的解析帮你弄懂了一道题，欢迎点亮右上角的 **★ Star**，也可以把 [mentorai.top](https://mentorai.top/) 分享给一起备考的朋友。

<sub>这里是 Linear 软考的产品介绍仓库，网站业务源码不在此仓库中。</sub>

<p align="center"><strong><a href="https://mentorai.top/?practice=daily">开始今天的练习 →</a></strong></p>
