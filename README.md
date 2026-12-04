# Hespethorn

**AI 应用工程师 · 智能体控制与临机决策**  
AI Application Engineer · Autonomous Agents and Real-Time Decision-Making

我本科是土木工程，现在做 AI 应用工程，主要方向是智能体控制与操作。我参与的是一条完整的应用链路：系统先识别环境与目标，再根据当前态势做临机判断，最后把决策交给执行模块，并用反馈确认结果。船舶避障是这条链路的一个实际应用。

## 我在做什么

- **目标识别与状态感知。** 将视觉模型接入实时视频流，结合定位、航行状态等信息，为下游提供可用的环境描述。除了识别结果，也关注数据是否及时、连续，以及不确定性是否能传递给下游。
- **临机决策。** 在船舶避障等场景中，环境会在任务执行过程中变化。我关注系统怎样根据新信息更新判断，以及感知输入延迟或缺失时，如何识别当前决策依据是否仍然有效。
- **智能体控制与操作。** 参与感知、决策和执行模块的接口集成与联调。验证的不只是指令能不能发出，也包括执行状态能不能反馈，以及异常、中断和恢复能不能被观察到。
- **模型部署与运行验证。** 将视觉推理接入工程系统，检查端到端延迟、持续运行稳定性和输入中断后的恢复。模型离线表现只是其中一项，整条链路在真实输入下能否稳定工作同样重要。

## 独立研究：运行时配置与软件可靠性

工作之外，我研究软件运行时如何安全地更改配置。关注两个具体问题：热更新和回滚时，并发读取能否始终看到同一份自洽的配置？长时间运行、频繁更新时，旧版本的保留会带来多少内存与延迟开销？我用可复现的对照实验区分已经验证的行为和仍待验证的假设。

## 常用工具

| 用途 | 技术 |
| --- | --- |
| 视觉模型与推理集成 | Python、PyTorch、OpenCV、ONNX |
| 应用服务与设备接口 | C++、MQTT、Protobuf、RTSP |
| 构建、部署与验证 | Linux、Git、CMake |

## In English

I’m an **AI application engineer** working on autonomous agents, with a focus on object recognition, real-time decision-making, and control and execution. Vessel collision avoidance is one application. My work spans connecting perception to downstream modules, deploying vision inference, and validating how the full system behaves when inputs are delayed, lost, or restored.

My independent research focuses on runtime configuration: how to preserve consistent reads during updates and rollback, and what version retention costs under sustained load.

**联系 / Contact:** [17362995493@163.com](mailto:17362995493@163.com)
