# 蔡云峰 · Yunfeng Cai

**我研究和开发面向金融投研的 AI Agent。**

我在西南财经大学与特拉华大学的中外合作项目金融数学（金融服务与量化分析方向）学习。做投研工具时，我关心两个问题：智能体对一家公司的判断，可以追溯到财报里的哪段原文？当模型预测市场波动会发生变化时，调整仓位对组合回撤有什么影响？

## 金融投研智能体

在我的独立项目里，研究从一个候选股票池开始。我结合宏观分析与 Fama–French 五因子模型筛选股票，再把公司财报切分成可检索的段落。智能体提取财务信息时附上原文引用，让我可以逐条核对它的依据。

我把宏观分析、风险审查和组合管理设计成三个智能体任务。候选股票的因子评分、财报证据和组合风险由此进入同一套研究流程。

## 上证 50 ETF 期权与仓位控制

我带队研究如何把波动率预测用于仓位调整。我们从期权价格反推隐含波动率，用时序卷积网络（TCN）学习波动变化，再用强化学习算法 PPO 根据预测信号和市场状态调整风险敞口。评估时，我们按时间顺序滚动训练和回测，观察模型在后续行情中的仓位变化与组合回撤。

## 三农政策智能体

在西南财经大学中国西部经济研究院，我负责团队三农政策智能体的**主流程编排和前端设计**。以起草一份乡村项目申报方案为例，用户需要知道哪些政策适用、本村有哪些数据支撑，以及哪些村庄的做法值得参考。

**主流程编排。** 我按 LangGraph 的节点与共享状态设计工作流。单独问政策时，系统进入政策检索分支。起草方案时，编排器并行调用政策检索、数据分析和相似村匹配，再把三路结果汇总成草稿。政策依据缺失或结果需要核实时，系统会将草稿标记为待人工复核。

**前端设计。** 我围绕智能对话、数据分析和相似案例设计了 Streamlit 工作台。对话页用引用卡片展示政策出处和原文摘录，数据页用图表展示统计结果，相似案例页标明候选村及其数据来源。遇到依据不足或工具调用失败时，界面会给出相应提示，方便用户判断下一步该核对什么。

团队公开了其中的政策检索与证据 Wiki 模块。温江样例演示了如何按地区和参考日期查询，再回到原文核对依据。[检索模块源码](https://github.com/Team-for-Agent-in-the-Three-Rurals/RAG) · [运行温江样例](https://github.com/Team-for-Agent-in-the-Three-Rurals/RAG/blob/main/docs/quickstart.md) · [检索评测方法](https://github.com/Team-for-Agent-in-the-Three-Rurals/RAG/blob/main/docs/evaluation.md)

<details>
<summary><strong>English overview</strong></summary>

I research and build AI agents for investment research. I study financial mathematics at Southwestern University of Finance and Economics and finance at the University of Delaware through a dual-degree program.

In an independent project, I combined factor-based stock screening with agents that retrieve and cite passages from financial statements. I also led a study of SSE 50 ETF options, using volatility forecasts to guide position sizing and walk-forward backtests to examine drawdowns.

As a research assistant at SWUFE, I am responsible for workflow orchestration and front-end design for a rural policy agent. For a project proposal, the workflow retrieves policies, analyzes village data and finds comparable villages in parallel, then assembles a draft and flags missing evidence for review. I designed the Streamlit interface so users can read the cited passages, explore the data and see where a suggested comparison comes from.

</details>
