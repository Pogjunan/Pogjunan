# Junhan Jeon

I studied Statistics at Jeonbuk National University, with minors in Mathematics and AI & Big Data. My research has focused on forecasting solar irradiance from satellite imagery and correcting wind speed forecasts from numerical weather models. I enjoy turning ideas from papers into code and designing experiments that show where a model works and where it fails.

I’m now exploring how to bring that approach to manufacturing and automation, especially visual inspection and equipment monitoring under changing operating conditions. I’m interested in how camera and sensor data can help models stay useful when production conditions change.

## Selected projects

- **[diffusionPack](https://github.com/Pogjunan/diffusionPack)**: A PyTorch package for studying and implementing diffusion models. It includes examples for image generation, restoration, and spatiotemporal forecasting, with DDPM and DDIM sampling for the basic models. [DDIM implementation](https://github.com/Pogjunan/diffusionPack/blob/main/diffusionpack/ddim.py) · [Solar forecasting example](https://github.com/Pogjunan/diffusionPack/blob/main/README.md#3-solar-irradiance-forecasting-ddim-50)
- **SM-Diff**: First-author research on conditional diffusion for solar irradiance forecasting. I used recent changes in observed irradiance to adapt the noise schedule across the forecast map, then implemented and evaluated the approach.
- **WRF wind speed correction**: I implemented and evaluated a residual correction model using XGBoost and a graph convolutional network, with separate tests on held-out stations and later time periods.

## Publication

H. Kim, **J. Jeon**, J. Wie, J. Yeom, and G. Kim. [Spatiotemporal Attention With Conditional Feature Modulation for Satellite-Based Solar Irradiance Prediction](https://doi.org/10.1109/LGRS.2025.3647285). *IEEE Geoscience and Remote Sensing Letters*, vol. 23, Art. no. 1000605, 2026.

**Tools:** Python · PyTorch · R · Git · Linux

- Email: jjh15063@gmail.com
