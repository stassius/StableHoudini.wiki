## What are models (checkpoints)?
Models are large files containing all the weights for your neural network. They are responsible for all the generated anime girls out there. Without a model, you will be unable to generate anything.

## Which model to use?
If you're serious about your Stable Diffusion works, you would never use the standard SD models. They are more like base models intended to be fine-tuned. The process of fine-tuning a model often called a Dreambooth training. You can train your own model based on a standard one, or you can just choose from dozens existing fine-tuned models on https://civitai.com/.

I would recommend next models: DreamShaper, Deliberate, RealisticVision. But you can choose any model you like. 

## How to set up the model?
Download it and put to `webui/Models/StableDiffusion`. You can add a subfolder here, so the model will appear inside this subfolder in the list, so it's easier to find it. In order for the model to appear in the list, press the refresh icon next to it.

## How to use the model in Stable Houdini?
In Stable Houdini just put an SD Switch Model node and choose it from the list. It will be loaded when the node is cooked. If the model is already loaded, it will not take long. Alternatively you can choose the model on the SD Dream node, but be aware, that the model will be loaded immediately after you choose it. If you use different models in your networks, they will be loaded and unloaded after the cook, it can take time. I recommend to use the SD Switch Model node unless you know what are you doing.

![image](https://github.com/stassius/StableHoudini/assets/35260274/a43b051a-dd86-4714-9340-d85960a49db8)
