# AI领域论文及阅读笔记

我是BUPT的一名本科生，作为一个学术小白，我阅读了一些高质量论文，这些论文有些是自己寻找到的，有些是学术前辈和老师推荐的，包含了人工智能领域的各个子领域的论文，论文主要来自于AI领域的顶尖会议和期刊，核心聚焦于多模态领域（这也是我最感兴趣的领域），项目中包含了阅读的论文的pdf和阅读所作的笔记或者PPT，如果你也对这些论文感兴趣，可以看看，但我的能力有限，笔记中所作的一些观点可能有错误，还请您指正，为了展现对于论文著作版权的尊重，仓库中不存储论文的原始pdf，但提供对应的链接或者doi，请自行寻找。

## 说明
多模态发展过快，我投降了，foundation model已经无敌了，目前转向做Agent了

本仓库中的 **笔记** 采用 **CC BY-NC-SA 4.0**，详见 [LICENSE_CC_BY_NC_SA.txt]，请您合理使用仓库中的文件

## 点击标题即可直达笔记

## 笔记目录
1. 多模态领域
   - [MMPareto Boosting Multimodal Learning with Innocent Unimodal Assistance](<多模态/MMPareto Boosting Multimodal Learning with Innocent Unimodal Assistance.pdf>)  
     使用改良的Pareto应用于多模态学习领域，解决了原有的Pareto应用于多模态学习领域会损害模型泛化能力的问题  
     论文链接：[MMPareto Boosting Multimodal Learning with Innocent Unimodal Assistance](https://doi.org/10.48550/arXiv.2405.17730)
     
   - [Harnessing Frozen Unimodal Encoders for Flexible Multimodal Alignment](<多模态/Harnessing Frozen Unimodal Encoders for Flexible Multimodal Alignment.pdf>)  
     本篇论文基于团队上一研究成果，通过引入CKA标准衡量单模态编码器间的相似性，挑选出较为相似的编码器对，并且通过一个轻量化的投影器将其连接在一起，实现多模态能力  
     论文链接：[Harnessing Frozen Unimodal Encoders for Flexible Multimodal Alignment](<https://openaccess.thecvf.com/content/CVPR2025/papers/Maniparambil_Harnessing_Frozen_Unimodal_Encoders_for_Flexible_Multimodal_Alignment_CVPR_2025_paper.pdf>)

   - [Lost in Embeddings: Information Loss in Vision–Language Models](<多模态/Lost in Embeddings Information：Loss in Vision–Language Models.pdf>)  
     本篇论文研究了使用投影器实现的VLM中投影器造成的表征信息损失，并研究了这种损失对于模型性能的影响  
     论文链接：[Lost in Embeddings: Information Loss in Vision–Language Models](<https://arxiv.org/pdf/2509.11986>)

   - [Quantifying Representation Reliability in Self-Supervised Learning Models](<多模态/Quantifying Representation Reliabilityin Self-Supervised Learning Models.pdf>)   
     本片论文研究了在没有下游任务的场景下，我们如何度量自监督的预训练模型产生的表征的质量，这直接影响了使用预训练模型进行微调的下游任务模型的性能  
     论文链接：[Quantifying Representation Reliability in Self-Supervised Learning Models](<https://arxiv.org/pdf/2306.00206>)  
     
3. RAG领域
   - [Retrieval-Augmented Generation for Large Language Models A Survey](<RAG/Retrieval-Augmented Generation for Large Language Models A Survey.pdf>)  
     一篇RAG的综述文章，适合想要初步了解这个方向的学习者  
     论文链接：[Retrieval-Augmented Generation for Large Language Models A Survey](https://simg.baai.ac.cn/paperfile/25a43194-c74c-4cd3-b60f-0a1f27f8b8af.pdf)
