You can't generate images on multiple GPUs at the moment, but you can create multiple A1111 instances for each GPU you have in your system, and use them for different tasks. For example you can generate on one GPU, upscale on another. This way you can save GPU memory and speed up the work.

In order to do this you have to create a couple of copies of the webui-user.bat (or .sh for Mac and Linux) files and add a CUDA_VISIBLE_DEVICES variable in each of them.

So if you got two GPUs, you can create two files and start two instances of Automatic1111 simultaneously. Their URLs will have different ports.

![image](https://github.com/stassius/StableHoudini/assets/35260274/4cda2511-e56d-4276-b18d-42da51ff774f)
![image](https://github.com/stassius/StableHoudini/assets/35260274/5f8aba9b-434d-43dc-a91f-b2aacf7003ee)

In Stable Houdini you can switch particular nodes to the Custom URL mode and change the port to the second GPU instance.

![image](https://github.com/stassius/StableHoudini/assets/35260274/82cf32f5-7b0a-4c84-a2b1-37e050e1fec9)
