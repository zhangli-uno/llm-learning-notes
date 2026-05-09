# Transformer 学习笔记

## 1. 整体架构

Transformer 由 Encoder 和 Decoder 两部分组成，核心是 Self-Attention 机制。

```
Input -> [Embedding + Positional Encoding]
     -> [Encoder x N]
     -> [Decoder x N]
     -> [Linear + Softmax]
     -> Output
```

## 2. Self-Attention 详解

### 2.1 计算公式

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$

### 2.2 为什么除以 $\sqrt{d_k}$？

防止点积过大导致 softmax 梯度消失。

### 2.3 多头注意力 (Multi-Head)

让模型同时关注不同位置的不同表示子空间：

$$\text{MultiHead}(Q,K,V) = \text{Concat}(\text{head}_1, ..., \text{head}_h)W^O$$

## 3. Positional Encoding

因为 Self-Attention 没有顺序信息，需要加入位置编码：

$$PE_{(pos, 2i)} = \sin(pos / 10000^{2i/d_{model}})$$
$$PE_{(pos, 2i+1)} = \cos(pos / 10000^{2i/d_{model}})$$

## 4. Layer Normalization

Transformer 使用 Pre-LN（先归一化再计算）：

```python
x = x + Attention(LayerNorm(x))
x = x + FFN(LayerNorm(x))
```

## 5. 实验记录

### 实验 1：不同层数对性能的影响

| 层数 | 参数量 | 训练速度 | 模型质量 |
|-----|-------|---------|---------|
| 4   | 84M   | 快      | 一般    |
| 6   | 125M  | 中等    | 较好    |
| 12  | 250M  | 慢      | 好      |

### 实验 2：Attention Head 数量

- Head 数量增加，模型可以学习更多不同的表示
- 但计算量也会增加
- 通常 d_model / n_heads = 64 或 128 效果较好

## 6. 参考资料

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [The Illustrated Transformer](http://jalammar.github.io/illustrated-transformer/)
- [Andrej Karpathy: Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY)
