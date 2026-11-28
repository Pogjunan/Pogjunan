## About me

Hi, I’m Junhan Jeon. I studied statistics at Jeonbuk National University, with minors in mathematics and AI & Big Data. I’m interested in how machine learning models use observations to make predictions, and what happens when the conditions they learned from change.

I came to these questions through weather forecasting. When I read a paper, I like to figure out why the authors made a particular choice, write a small implementation, and see what changes when I try something different. That’s also why I started [diffusionPack](https://github.com/Pogjunan/diffusionPack).

## Research interests

- **Conditional generative modeling.** I’m curious about which parts of an observed history a model needs to make a useful forecast. For example, when clouds move quickly through one part of a satellite image and the rest stays stable, how should the model use the same sequence of past images in those two areas?
- **Domain adaptation and robust prediction.** I want to understand what a model can reuse when it moves to a different site, machine, or operating condition. I’m especially interested in how to tell which relationships still hold when only a few labeled examples are available from the new setting.
- **Multimodal learning for industrial AI.** I’m interested in what cameras and sensor readings can tell us together. A camera might show a visible defect, while sensor history might reveal what changed before it appeared. I’d like to learn when combining those signals helps and when one is enough.

## Current focus

I’m using [diffusionPack](https://github.com/Pogjunan/diffusionPack) to work through DDPM, DDIM, and conditional diffusion in PyTorch. The part I enjoy most is tracing a sampling equation into code and using a small experiment to see what the equation predicts. Forecasting is one reason I keep coming back to these models: it gives me a concrete way to ask what a model can infer from the information available at prediction time.

## Background

Probability and linear algebra help me read model derivations and make sense of implementation choices. I like to test my understanding by working out a small example before moving on to a full experiment, especially when two methods look similar on paper but behave differently in code.

## Long-term interests

I’d like to learn how AI models fit into real systems, especially in smart factories and, longer term, smart farming. For a visual inspection or equipment monitoring tool, I’m curious about what happens after a prediction: who acts on it, what a false alarm costs, and how to tell when the model needs to be updated. Those questions are part of what draws me to applied AI and automation.

## Contact

- Email: jjh15063@gmail.com
