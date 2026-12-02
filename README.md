# 蔡云峰 · Yunfeng Cai

**金融数学本科生，做政策检索与量化投研。**  
Financial Mathematics at Southwestern University of Finance and Economics · Finance at the University of Delaware

我在西南财经大学中国西部经济研究院做研究助理，关心智能体怎样查清一项政策适用于哪个县、哪个时间点。在量化研究里，我关心另一个问题：预测到波动率变化之后，仓位该怎么调？

## 三农政策智能体

我参与了团队的 LangGraph 工作流设计，也把政策文件和乡村发展案例整理成可检索的资料。团队公开了其中的 **RAG 与证据 Wiki** 模块。

以“温江城乡融合政策”为例，运行仓库里的历史样例，可以看到一次查询如何带上地区和参考日期，以及返回的证据如何定位到原文。这个样例只用 Python 标准库，在本地就能运行。

[项目源码](https://github.com/Team-for-Agent-in-the-Three-Rurals/RAG) · [运行温江样例](https://github.com/Team-for-Agent-in-the-Three-Rurals/RAG/blob/main/docs/quickstart.md) · [检索效果怎么评](https://github.com/Team-for-Agent-in-the-Three-Rurals/RAG/blob/main/docs/evaluation.md)

## 量化研究

**上证 50 ETF 期权 · 从波动率预测到仓位调整**  
我带队从期权价格反推隐含波动率，用时序卷积网络（TCN）学习波动变化，再用强化学习算法 PPO 调整风险敞口。我们按时间滚动做样本外回测，观察仓位调整怎样影响组合回撤。

**AI 投研工作流 · 从候选股票回到财报原文**  
在这个独立项目里，我先用 Fama–French 五因子筛选股票，再让投研智能体检索财报，把提取的信息连回原文，供宏观分析、风险审查和组合管理环节交叉核对。

<details>
<summary><strong>English overview</strong></summary>

I'm Yunfeng Cai, a dual-degree undergraduate studying financial mathematics and finance. At SWUFE's China Western Economic Research Institute, I help design agent workflows and organize policy sources for rural development research. Our team's public repository shows how a policy query can be traced back to a specific passage.

In quantitative finance, I led a project on volatility forecasting and position sizing for SSE 50 ETF options. I also built an investment research workflow that connects stock screening with source-cited financial statement analysis.

</details>
