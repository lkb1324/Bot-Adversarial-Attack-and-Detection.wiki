Dai E, Lin M, Zhang X, et al. Unnoticeable backdoor attacks on graph neural networks[C]//Proceedings of the ACM Web Conference 2023. 2023: 2263-2273.

Li Y, Jiang Y, Li Z, et al. Backdoor learning: A survey[J]. IEEE Transactions on Neural Networks and Learning Systems, 2022, 35(1): 5-22.

Liu Y, Ma X, Bailey J, et al. Reflection backdoor: A natural backdoor attack on deep neural networks[C]//Computer Vision–ECCV 2020: 16th European Conference, Glasgow, UK, August 23–28, 2020, Proceedings, Part X 16. Springer International Publishing, 2020: 182-199.利用物理反射模型的数学建模提出反射后门，是对触发器隐蔽性的提升方法

Saha A, Subramanya A, Pirsiavash H. Hidden trigger backdoor attacks[C]//Proceedings of the AAAI conference on artificial intelligence. 2020, 34(07): 11957-11965. 用正确标签标记触发器，而不是额外指定目标标签

Liu X, Jia X, Gu J, et al. Does few-shot learning suffer from backdoor attacks?[C]//Proceedings of the AAAI Conference on Artificial Intelligence. 2024, 38(18): 19893-19901.针对少样本学习的后门攻击方法FLBA，通过优化触发器的嵌入偏差和生成隐蔽的吸引与排斥微扰，在提高攻击成功率的同时保持模型对干净样本的高准确率与攻击隐蔽性。

An S, Chou S Y, Zhang K, et al. Elijah: Eliminating backdoors injected in diffusion models via distribution shift[C]//Proceedings of the AAAI Conference on Artificial Intelligence. 2024, 38(10): 10847-10855.对扩散模型进行后门攻击（输入是高斯噪声，输出是图像），攻击目的是输入干净数据时生成干净图像，输入带有触发器的噪声数据时，输出目标图像。触发器生成：反转触发器在模型推理过程的多个步骤中保持相对分布偏移；后门检测：基于一致性得分和总方差损失；后门移除：设计损失函数减少分布偏移并鼓励干净分布

Wang, T., Yao, Y., Xu, F., Xu, M., An, S., & Wang, T. (2024). Inspecting Prediction Confidence for Detecting Black-Box Backdoor Attacks. Proceedings of the AAAI Conference on Artificial Intelligence, 38(1), 274-282. 分析：后门攻击会使模型在目标标签上存在统计学上的置信度偏高。DTINSPECTOR通过检查数据样本的预测置信度，对预测结果的转移比率进行异常检测，以识别被后门攻击的模型和感染的标签。

Yang Y, Li Q, Jia J, et al. Distributed backdoor attacks on federated graph learning and certified defenses[J]. arXiv preprint arXiv:2407.08935, 2024.对FedGL进行有效、隐蔽和持久的后门攻击。攻击使用子图作为触发器，并设计了一个自适应触发器生成器，可以导出每个图的有效触发位置和形状。经验防御很难检测/移除生成的触发器。

[CCS'24] Zhang J, Chi J, Li Z, et al. Badmerging: Backdoor attacks against model merging[J]. arXiv preprint arXiv:2408.07362, 2024. Model Merging直接将多个精细调整的特定于任务的模型合并到一个合并模型中，而不需要额外的训练。MM由于合并过程容易受到后门攻击。badmerge是第一个专门为MM设计的后门攻击，允许攻击者通过贡献一个特定于任务的后门模型来破坏整个合并模型。该算法采用了两阶段攻击机制和基于特征插值的损失算法设计适合MM的后门攻击，可以联合攻击者（on-task attack）和其他贡献者（off-task attack）提供的任务，以新颖的攻击设计解决相应的独特挑战。

## clean label backdoor

将本就属于目标类别的样本作为攻击目标：可以在原本的数据集中选择一部分目标标签样本作为中毒样本，也可以合成属于目标标签的样本作为中毒样本。由于攻击样本的标签没有被篡改，与目标模型的正常训练样本标签一致，因而是更加隐蔽的后门攻击。

优势：

1. 不涉及数据集的标签更改，不需要攻击者对原始数据集做任何改动，只需新增触发器
2. 更加隐蔽，对被攻击者而言，攻击是完全合法的，中毒样本的真实标签不存在分布上的非法改动

缺点：

1. 由于原始样本的自然特征过于明显，可能掩盖触发器特征，使后门攻击效果减弱

Alexander Turner, Dimitris Tsipras, and Aleksander Madry. 2019. Label-consistent backdoor attacks. arXiv preprint arXiv:1912.02771 (2019).目标标签的中毒样本本身具有的自然属性可能强过触发器，使模型仍然学习到的是目标类别特征而非触发器的存在。使用GAN生成像目标样本但其实分布上难以辨别的中毒样本（插值扰动，使中毒样本插值偏向非目标标签），从而混淆目标类别特征，使触发器的存在成为最主要特征，从而强化后门攻击学习到的内容。

Yi Zeng, Minzhou Pan, et al. Narcissus: A Practical Clean-Label Backdoor Attack with Limited Information. (CCS '23). clean label backdoor的更现实场景。攻击者只需访问目标类别样本和公共分布外数据（POOD），无需依赖完整的训练数据集或非目标类别数据。面向目标类别的触发器优化（inward-pointing noise）使得攻击成本下降，同时确保触发器的鲁棒性。使用 POOD 数据和目标类别样本微调替代模型进行触发器优化，对目标模型架构和训练数据的变化有很强的适应性。

Saha A, Subramanya A, Pirsiavash H. Hidden trigger backdoor attacks[C]//Proceedings of the AAAI conference on artificial intelligence. 2020, 34(07): 11957-11965. 针对传统后门攻击的两点创新：①设置隐式触发器，触发器在训练阶段完全隐藏（通过优化触发器的视觉相似性实现），仅在测试阶段揭示；②清洁标签后门攻击，更加隐蔽。

Souri H, Fowl L, Chellappa R, et al. Sleeper agent: Scalable hidden trigger backdoors for neural networks trained from scratch[J]. Advances in Neural Information Processing Systems, 2022, 35: 19165-19178.



