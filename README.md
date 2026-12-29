# 你好，我是 yizihahamao-ctrl

[浏览个人作品集与交互实验 ↗](https://yizihahamao-ctrl.github.io/yizihahamao-ctrl/)

我在做中文检索、智能体工具调用和 AI 应用开发。我关心一个很具体的问题：**当模型给出结论时，用户能不能回到原始材料核对它？**

| 项目 | 可以亲自核对什么 | 技术栈 |
| --- | --- | --- |
| [NexusAI](https://github.com/yizihahamao-ctrl/nexusai-workbench) | 同一问题下，哪些文档被召回，重排后谁到了第一位 | FastAPI · Vue 3 · LangGraph · MCP |
| [简历智筛](https://github.com/yizihahamao-ctrl/resume-screening) | 一条岗位要求对应简历的哪一页、哪句话 | Node.js · OCR · IndexedDB |
| [AgentPV](https://github.com/yizihahamao-ctrl/AgentPV) · 团队项目 | 从光伏和储能告警回看传感器读数与检索依据 | ONNX Runtime · FastAPI · Streamlit |
| [Trade-off Lab](https://github.com/yizihahamao-ctrl/trade-off-lab) · 团队项目 | 同一批任务在 26 种调度配置下，完工时间、能耗和 P95 延迟如何变化 | Python · Plotly · JavaScript |

## 一次中文检索排错

“太阳能板除尘需要留什么证明？” 原来的检索器把《会话过期》排在《组件清洁》前面，原因之一是它匹配到了“需要”。在 [NexusAI 检索实验室](https://github.com/yizihahamao-ctrl/nexusai-workbench#为什么会找错文档)，可以分别开关查询改写和重排，观察目标文档如何回到首位。

[![NexusAI 检索实验室中两种策略的证据对照](https://raw.githubusercontent.com/yizihahamao-ctrl/nexusai-workbench/main/docs/images/lab.png)](https://github.com/yizihahamao-ctrl/nexusai-workbench)

在 168 道合成定位题里，前五名包含目标文档的题数从 **127 增至 159**。再加上严格筛选，32 道无关题全部返回空结果，代价是少找对 24 道定位题。

[查看评测对照](https://github.com/yizihahamao-ctrl/nexusai-workbench#评测结果) · [阅读检索实现](https://github.com/yizihahamao-ctrl/nexusai-workbench/blob/main/backend/advanced.py) · [查看智能体工作流](https://github.com/yizihahamao-ctrl/nexusai-workbench/blob/main/backend/workflow.py)
