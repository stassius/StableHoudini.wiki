## What is Instruct pix2pix?
Instruct pix2pix is a model that lets you change an image using text instructions like "make his hair blue" or "turn it into a wood carving".

Long story short, the initial implementation of Instruct p2p in Automatic1111 became obsolete as we can do the same with a ControlNet model. It's way more convenient, as it can work with hi-res images and there is no hassle with the double denoising strength setting.

## How to use it in Stable Houdini?
Put your image to ControlNet, set the ControlNet preprocessor to "none" and model to Control_v11e_sd15_ip2p, put your instruction into the prompt field and you're good to go. It works in both text2image and image2image modes. You can use it with FullHD images as well.

![image](https://github.com/stassius/StableHoudini/assets/35260274/0793574a-f0d3-4e1d-9164-b12378485b3a)

## Example

**Initial image**
![00951-3078209812](https://github.com/stassius/StableHoudini/assets/35260274/e836f279-1801-497f-8d4a-3a6f77e20b55)

**Turn it into a drawing**
![Stable_Diffusion_Dream2_0](https://github.com/stassius/StableHoudini/assets/35260274/bef1de9d-9ff9-447a-88db-ee4482b52ef0)

**Make it an evening scene brightly lit with fire**
![Stable_Diffusion_Dream3_0](https://github.com/stassius/StableHoudini/assets/35260274/2bc0356a-b0dd-422f-bffa-bc191ac7cf5e)

