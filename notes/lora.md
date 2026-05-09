# LoRA 微调学习笔记

## 1. 什么是 LoRA？

LoRA (Low-Rank Adaptation) 是一种参数高效的微调方法。

核心思想：冻结预训练权重，只训练低秩分解矩阵。

$$W' = W + \Delta W = W + BA$$

其中 $B \in \mathbb{R}^{d \times r}$, $A \in \mathbb{R}^{r \times k}$, $r \ll \min(d, k)$

## 2. 为什么有效？

- 原始参数：$d \times k$
- LoRA 参数：$d \times r + r \times k = r(d + k)$

当 $r = 8$, $d = k = 4096$ 时：
- 原始：16M 参数
- LoRA：65K 参数（减少 99.6%）

## 3. 实验配置

```python
lora_config = {
    "r": 8,              # 秩
    "alpha": 16,         # 缩放因子
    "dropout": 0.05,
    "target_modules": ["q_proj", "v_proj"],
}
```

## 4. 训练流程

1. 加载预训练模型
2. 冻结所有参数
3. 添加 LoRA adapter
4. 在目标任务上训练
5. 保存 adapter 权重

## 5. 待实验

- [ ] 不同 rank 值对效果的影响
- [ ] target_modules 选择策略
- [ ] QLoRA (量化 + LoRA) 实验
