# 你好，我是 Hespethorn 👋

**AI 应用工程师｜识别结果分析 · 临机决策 · 智能体应用**

在船舶避障场景里，识别到一艘船只是第一步。数据是什么时候来的？它描述的是不是当前态势？如果结果断了一段，恢复后又该怎么接上？这些是我在应用侧要处理的问题。

## ⚓ 从识别结果到可用的决策输入

我参与的项目围绕智能体的临机决策、控制与操作。模型训练由同事负责，我的工作从**接收识别结果**开始：分析输出、把它和其他状态信息放到一起做计算，再将结果交给决策或控制模块使用。

- **接入与核对** · 处理识别结果、船舶自动识别系统（AIS）和导航状态等输入，核对数据何时产生、是否缺失、能否放在一起比较。
- **分析与计算** · 结合船体状态理解识别结果，把零散的观测整理成下游能用的状态；遇到信息滞后或互相矛盾时，保留不确定性，不把旧结果当成当前事实。
- **联调与验证** · 通过消息接口连接上下游，观察计算结果有没有被正确接收和使用。除了正常流程，也检查输入中断、恢复与状态不一致时的系统表现。

**工程工具** · C++ / Python · MQTT / Protobuf · Linux / Git / CMake

## 🔬 工作之外：运行时配置与可靠性

我从土木工程转向软件，现在也独立研究运行时配置。热更新时，两个相关字段会不会被读成不同版本？历史列表里只留了几代配置，如果有消费者一直拿着旧视图，实际内存又会怎样？我喜欢把这类问题缩成能复现的小实验，再用测量回答。

- **并发一致性** · 不可变快照、热更新与回滚，关注读者实际能看到什么。
- **稳定性与开销** · 对照测试、长时间运行与资源观测，关注代价在哪里、结论在哪些条件下成立。

## 🌐 In English

I’m an **AI application engineer** working on the application side of autonomous agents. My work starts with recognition outputs: I analyze them alongside other runtime inputs, compute the state that downstream modules need, and verify the handoff to decision and control components. Vessel collision avoidance is one application. My teammates train the recognition models.

Outside work, I run reproducible experiments on runtime configuration, concurrent reads, and the cost of retaining historical state.

**联系 / Contact** · [17362995493@163.com](mailto:17362995493@163.com)
