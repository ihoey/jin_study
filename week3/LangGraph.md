LangGraph
6个核心
受理申请， 同时构建，单侧，安全扫描，依赖审计，然后进行汇合，进行变更等级路由

跟agent自主式驱动的不同点，当前这步到下一步是有概率

LangGraph，是必须流经我设置的节点

图、节点、边、状态：每个方框是个节点，方框间连线是边，工单本身在节点间流转的数据是状态    流动的过程中就是状态的传递   带着状态在边上流经不同的节点，一直流到最后

• StateGraph 条件分支与循环：变更等级路由、冒烟失败回退、灰度异常回滚，3个分支2个循环 • ToolNode：四路并行检查的执行体

• Interrupt: M/H 审批和每次灰度推进的人工确认

• Checkpoint:H级审批可能跨天，进程也得能停得下来＋重启接得上

• 调试与可视化：Mermaid（一种"用文字描述流程图、工具自动画成图”的格式）、astream 式输出、langgraph dev 本地 HTTP 服务

流程编排，选择LangGraph 步骤之间怎么走，中间数据该长什么样？然后呢langgraph本身呢，负责说按顺序来去执行。步骤多，有分支，有人工介入，还需要有这个中断恢复这个流成的，这样的场景
![alt text](image-5.png)
- LangChain 生态工具对比
  - LangChain 版本定位
    - 版本区分：LangChain 1.0 为底层版本，基于 LangGraph 开发；LangChain 2.0 为应用层版本，高层接口由 LangGraph 实现。
    - 核心功能：提供模型供应商统一调用接口，封装消息类型、工具声明、文档加载检索等通用组件。
    - 使用现状：当前较少用 LangChain 组合基础 Agent，更多采用各厂商推出的应用层 Agent SDK。
  - 竞品 Agent Scope：阿里开发的 Agent SDK，是 LangGraph 的竞品，覆盖模型接入、工具、记忆、多 Agent 消息交互等能力，国内使用人群增长较快。
- 周边工具差异对比
  - Dify 工具特点
    - 核心差异：Dify 为可视化拖拽式工作流搭建工具，节点可配置知识库、模型、外部 API、Skill 等，面向非专职开发者（业务、运营人员）。
    - 存在短板：扩展性受界面限制，不支持代码复刻、评审、版本管理与精细的中断恢复。
  - 观测平台工具
    - 共同功能：LangSmith 与 LangFuse 均为观测平台，不处理流程，仅记录模型/工具调用的输入输出、耗时、token 消耗，用于事后排查与效果评估。
    - 二者区别：LangSmith 是 LangChain 公司的商业产品，与 LangChain 生态集成顺畅；LangFuse 为开源产品，可私有化部署，数据不出公司，适配高合规要求行业。

动手编写代码前，需要将完整的业务流程进行拆分可执行的步骤
每一步是独立可交付工作单元，这每一步就是节点，
无依赖步骤的并行执行，存在依赖关系的串行


分级：根据敏感词和改动后果 将变更分为低中高级。等级越高，审批严格

##### 流程收尾规范与 LangGraph 落地匹配要求
- **流程收尾工作要求**: 全流程完成后需汇总审批记录输出报告，并将工单标记为发布成功、驳回或回退等最终状态来自
- **LangGraph 落地校验规则**: 需校验拆分的业务步骤可被 LangGraph 对应能力承接，无法承接需进一步细化拆分步骤来自
- **工单数据承载方案**: 工单作为贯穿流程的共享数据，由 LangGraph 的 State 对象承接，可在各阶段持续传递并补充数据字段
##### LangGraph 支撑工单流程的核心技术能力
- **流程编排与状态管理**: 以 graph 图结构完成全流程节点编排，State 能力支撑内容修改、保持原样等状态流转需求来自
- **跨进程中断恢复实现**: 通过中断加恢复命令实现等待人工确认需求，设计基于 SQLite 存储的 checkpoint 支持跨进程暂停与恢复来自
- **外部工具调用机制**: 调用外部工具时使用独立 tool node，各节点之间无相互依赖


先走主线，然后再走分支
先安装命令
pip install -r ./requirements.txt_
```
langgraph>=0.2.50
langchain-core>=0.3
langchain-openai>=0.2
langchain-deepseek>=0.1
langgraph-checkpoint-sqlite>=2.0
pydantic>=2.7
python-dotenv>=1.0
PyYAML>=6.0
typer>=0.12
rich>=13.7
httpx>=0.27
pytest>=8.0
pytest-asyncio>=0.23

```

TypedDict是python的一个静态检查，所有约定好的这个节点，都按这个字段的这个清单来去完成读写

主线 7节点：受理 ＞预发 ＞冒烟 >10% 50% 100% 完成报告。

每个节点就是一个普通 Python 函数：读 state，干一件事，返回字典。

检查/部署在这里用同步内联函数模拟，后续步骤再把它们升级为 ToolNode 工具。

 langgraph 是可以把节点返回的这个字段作为我们的这个本轮的更新内容的。
 有时候我只返回我的这个增量的这个信息，那这边返回之后呢，最后我再把每个字段的这个配置信息给它写回我们刚才看到的state。


 ""主线 7节点用普通边串起来。本步骤没有任何 add_conditional_edges。"！！！

from

_future_ import annotations

from langgraph.checkpoint.memory import InMemorySaver from langgraph.graph import END, START, StateGraph

import nodes

from state import ReleaseState

def build_graph(checkpointer=None):

builder = StateGraph(ReleaseState)

builder.add_node("intake", nodes.intake)

builder.add_node("deploy_staging", nodes.deploy_staging) builder. add_node("smoke_test", nodes. smoke_test) builder.add_node("canary_10", nodes.canary_10) builder. add_node ("canary _50", nodes. canary_50) builder.add_node("canary_100", nodes.canary_100) builder.add_node("finalize", nodes.finalize)

builder. add_edge (START, "intake")

builder. add_edge("intake", "deploy_staging") builder.add_edge("deploy_staging", "smoke_test") builder.add_edge("smoke_test", "canary_10") builder.add_edge("canary_10", "canary_50") builder. add_edge("canary_50", "canary_100")

builder.add_edge("canary_100", "finalize") builder. add_edge ("finalize", END)

return builder.compile(checkpointer=checkpointer or InMemorySaver())


![alt text](image-6.png)

为什么需要langgraph
- 知识局限性，联网
- 不具备上下文记忆
![alt text](image-7.png)
![alt text](image-8.png)

langchain 1.x 是大模型链式
deep agent agent harness

四大金刚
langchain langgraph  deepAgent langsmith

结论：如果你需要构建简单的智能体应用，无需复杂的编排需求，那就选择

LangChain,
其核心思想是将智能体内部抽象为一张有向图。

•节点（Node）：代表独立的功能单元或决策点。」
•边（Edge）：定义了节点之间的流转条件与路径。
• 状态（State）：作为一个共享上下文，在节点间传递并持久化存储任务信息。

Deep Agent是新推出的全新组件，被定位为 Agent Harness（智能体执行框架）。它构建于 LangChain 与LangGraph 之上，增加了规划能力、文件系统、子 Agent等高级功能。旨在让开发者无须从零构建复杂的控制逻辑，即可创建具备深度规划、长期记忆与多专家协作能力的智能体。

#### LangSmith 的核心目标如下：

• 全链路追踪：可视化追踪模型调用、提示词输入、结果输出、工具使用等行为。

•调试与优化：发现运行中智能体的异常行为与性能瓶颈。

•评测与质量控制：支持人工与自动化评测，量化智能体表现。

• 团队协作：支持多人共享测试集与调用记录。

LangSmithEx: https://www.langchain.com/langsmith

##### conda和uv类似
下载https://www.anaconda.com/download/success

开始下载langchain1 和解释器
conda create --name langchain1.2 python=3.13.12

【【【‘