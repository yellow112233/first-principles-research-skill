# 计算机科研中的第一性原理

[English](README.md)

这是一份面向整个计算机领域的 Agent Skill。它把计算机中的常见原则与哲学里的典型问题转成可操作的研究方法。遇到一个有意思的失败、约束或反常结果时，先弄清问题依赖什么假设，再推导一个具体机制，最后用实验、反例或证明来检验。

| 你想解决的问题 | 可以从哪里找思路 |
| --- | --- |
| 同一个问题总得到类似方案 | [推导方法](skills/first-principles-research/references/methods.md)中的重写问题、构造反例、迁移关系与交换处理顺序 |
| 想把分层、残差等原则从熟悉的领域迁移到新任务 | [计算机原则](skills/first-principles-research/references/principles.md)中的表示、分解、时间、资源、可靠性与评测 |
| 想从哲学里找灵感 | [哲学视角](skills/first-principles-research/references/philosophy.md)中的身份与类别、知识与证据、因果与反事实、时间与过程、伦理与价值 |
| 想看原则如何产生一个可测试的方案 | [跨领域案例](skills/first-principles-research/references/cases.md) |

例如，一个离线应用在设备重新连线后会重复保存。可以先问「这是一个新请求，还是同一项操作又被送了一遍？」如果两次传输代表同一项操作，就可以用稳定的操作标识来定义行为，再测试重复传输、乱序和保存后中断会造成什么结果。这个例子把哲学里的**身份判定**转成了系统的**事件语义**。

## 使用

通过 Codex 的技能安装器安装 [技能目录](https://github.com/yellow112233/first-principles-research-skill/tree/main/skills/first-principles-research)，或将完整文件夹复制到客户端的技能目录。然后在对话中调用 `$first-principles-research`。

> 用 $first-principles-research 分析我的课题。从失败现象里找隐藏假设，给出两个机制不同的方案。每个方案写明适用条件、最近的已知方法以及最小验证实验。

库中的条目可以继续扩展。添加一个思想时，说明它让设计中的哪个部分发生变化，并给出一个可以区分解释的测试。
