## Introduction
Transformer model has its unique way to do learning rate scheduling. Usually it has a warmup phase and a decay phase. During warmup phase, the learning rate increases linearly, while decays in reservse-square or exponential method. There are many configurations about such kind of scheduling and many of them are included in [tensor2tensor](https://github.com/tensorflow/tensor2tensor). In order to follow the lastest progress, we manage to make our code compatible with t2t on this part. Some work are still working in progress. 

## Overview

T2T now has two kinds of scheduling configuration: legacy configuration, which is the same as the method in [*Attention is All You Need*](https://arxiv.org/abs/1706.03762), and a factored configuration, which combines different kinds of scheduling in different timesteps. This code now only support the former one, and is working on implement the latter.

## Legacy Scheduling (Noam)
The overall formular about legacy scheduling, or Noam, is
![\text{lrate} = \text{ret} \text{opt\_corr} * \text{init\_lr}](https://latex.codecogs.com/svg.latex?x%3D%5Cfrac%7B-b%5Cpm%5Csqrt%7Bb%5E2-4ac%7D%7D%7B2a%7D)
where $\text{init\_lr}$ is the initial learning rate, $\text{opt\_corr}$ a fixed value correlated to specific optimizer, and $\text{ret}$ a function of update steps.

As we use Adam to train transformer, $\text{opt\_corr}$ is set to 0.002 in T2T. Noam computes \text{ret} in this way:
$$
ret = 5000.0 * d_{model}^{-0.5} * \min(t * \text{warmup\_steps}^{-1.5}, t ^{-0.5})
$$
where $d_{model}$ is the dimension of model, t the current training step (start from 1), and $\text{warmup\_steps}$ a given warmup steps.

T2T has two version settings, base_v1 and base_v2. In base_v1, $\text{warmup\_steps}=4000$ and $\text{init\_lr} = 0.1$. In base_v2, $\text{warmup\_steps}=8000$ and $\text{init\_lr} = 0.2$.

**How to configure noam in our code** Take base_v1 as example, we can configure it in yaml file like below:

``` YAML
optimizer_configs:
  optimizer: "adam"
  learning_rate: 0.1
  schedule_method: noam
  scheduler_configs:
    d_model: 512
    warmup_steps: 4000
```