# Lecture 10 · Sequence modelling and Transformers

**Supplement · 补充笔记**

## Recurrent models

An RNN updates a hidden state from the current input and the previous hidden state. The same parameters are used at every step. During backpropagation through time, repeated products of derivatives can make the gradient vanish or explode. LSTM and GRU use gates to control what information is retained or replaced.

## Self-attention

In a self-attention layer, the queries, keys, and values come from the same sequence. Each query is compared with the keys, the resulting scores are normalized with softmax, and the weights form a weighted sum of the values.

$$
\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V
$$

The scaling uses the dimension of each key, $d_k$. Multi-head attention uses separate learned projections so different heads can attend to different relationships. Positional information gives the model access to token order.

## Encoder and decoder

- An encoder can attend to tokens on both sides of a position. BERT uses this structure to build contextual representations.
- An autoregressive decoder uses a causal mask so a position cannot attend to future tokens. GPT generates the next token from the prefix.
- A sequence-to-sequence Transformer can combine a source encoder with a target decoder. Cross-attention uses decoder queries and encoder keys and values.
