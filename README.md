<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/guangzhou-night.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/guangzhou-day.png">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/guangzhou-night.svg">
  <img src="./assets/guangzhou-day.svg" width="100%" alt="Howen 的像素广州，列车沿着珠江进站，远处是广州塔。">
</picture>

**你好，我是 Howen。** 广东工业大学计算机科学与技术专业本科生，平时给 AI Agent 写工具，也在研究边缘节点该缓存哪些模型。

[博客园](https://www.cnblogs.com/howen/) · [全部仓库](https://github.com/reminderxxx?tab=repositories)

## 我做的工具

**[Project Map](https://github.com/reminderxxx/project-map-awesome-skill/blob/master/project-visual-map-manager/README.zh-CN.md)** · `Codex Skill`<br>
新仓库从哪读起？我把目录和依赖画成可搜索的 HTML 地图，也给 Agent 生成一份 [Markdown 索引](https://github.com/reminderxxx/project-map-awesome-skill/blob/master/PROJECT_STRUCTURE.md)。

**[论文查重程序](https://github.com/reminderxxx/3124004132/tree/main/3124004132)** · `Python` · [开发复盘](https://www.cnblogs.com/howen/p/22985355)<br>
增删段落后，第一版算出的相似度仍接近 0.99。我先[调整了算法](https://github.com/reminderxxx/3124004132/blob/main/3124004132/ALGORITHM_NOTES.md)，再用 `cProfile` 查性能。原以为慢在文本清洗，结果是反复校验特征向量。去掉冗余校验后，同一对文本的 [40 轮对比](https://github.com/reminderxxx/3124004132/blob/main/3124004132/PERFORMANCE_REPORT.md)显示，查重函数平均耗时从 **80.3 ms 降到 43.4 ms**。

## 缓存满了，换掉谁？

边缘节点只能缓存两个模型。从空缓存开始，它依次收到 `A → B → A` 三次请求。现在要给 `C` 腾出一个位置。

<details>
<summary>换掉 A，它最早进来</summary>

下一次请求恰好是 **B**，直接命中。你用的是先进先出（FIFO），即使 A 刚刚被用过，它依然最先出局。

</details>

<details>
<summary>换掉 B，最近用过的是 A</summary>

下一次请求恰好是 **B**，得再加载一次。你用的是最近最少使用（LRU）。要是下一次请求的是 A，结果就反过来了。

</details>

换一个请求，结果就会变。我正在探索如何用强化学习（PPO、MAPPO）做移动边缘计算（MEC）中的模型缓存调度。

<details>
<summary>更多经历与常用工具</summary>

- **密盾智防** · 担任项目负责人，和团队一起梳理需求、分配任务，参加中国国际大学生创新创业大赛。
- **数字人交易平台** · 为数字人设计价格走势图，参与 H5 页面开发、前后端联调和小程序上线。
- **灯具控制平台** · 在企业软件组参与功能开发和测试。

我用 Python 做实验，用 C/C++ 练习数据结构，也用 JavaScript 和 TypeScript 写前端。在[第一篇软件工程随笔](https://www.cnblogs.com/howen/p/22850351)里，我也写了做这些项目时的想法。

</details>
