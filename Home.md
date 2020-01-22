_This is the Wiki of **_OpenPTrack_SciArt_v1_** for artists and researchers, who do not have any knowledge of programming._

***

##  I. Get well prepare before installing the applications


* **NVIDIA CUDA Toolkit:** https://developer.nvidia.com/cuda-downloads
>[CUDA _index](https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/index.html)

> _**Issue**_: Failure to install CUDA on Windows;
>>**_Solution_**:
>>>  1. Make sure follow the default setting; 
>>>> ![Extraction Path](https://66.media.tumblr.com/12475bb84e2bf0daf1aad22105a3c37a/b75c54b9e2048981-10/s540x810/fd8590b62438795f3a81a17fc002c4070ffd3241.png)
>>>  2. Copy the document **CUDAVisualStudioIntegration** from the **Extraction Path**, and save it at the Desktop
>>>>![CUDAVisualStudioIntegration](https://66.media.tumblr.com/dca7f5cb810a489c7a2bf549f8094fb6/b75c54b9e2048981-9c/s500x750/f079e6ce9a09c2346831c5e960d07cad243b197c.png)
>>>>![The files in "CUDAVisualStudioIntegration"](https://66.media.tumblr.com/ca19d12fd1288731445acb97cdba813b/b75c54b9e2048981-bc/s540x810/8cd8ceef1bf7249d6c95d411a3f85fb9ed5abe10.png)
>>>>![Save the file on Desktop](https://66.media.tumblr.com/171f10b433f86deaabcd4b41904fa721/b75c54b9e2048981-89/s500x750/8059fab68c377fe96dee1cf4950a794b522bd236.png)
>>>  3. Go back to the installtion and then select "Costom (Advanced)" mode;
>>>>![Select Customer (Advanced)](https://66.media.tumblr.com/3208a66a477a58d947b6f7d6ab5f3ec8/b75c54b9e2048981-10/s540x810/8c812f74951dd2fe4498f39abb97cc92624ff21d.png)
>>>  4. Turn on the tag of **CUDA** and then seselect **Visual Studio Integration** 
>>>>![Deselect "Visual Studio Integration"](https://66.media.tumblr.com/dbaf9832a1d55f9a8bd67aae4e68861a/b75c54b9e2048981-27/s540x810/edece0cc44eee43797049a276a77a3055ed4e082.png)
>>>  5. Open up the PATH ***C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v10.2*** when finishing the installtion process; copy the file ***extra*** to the temporary file of ***CUDAVisualStudioIntegration*** saved at the Desktop on the step 2.
>>>>![Extras](https://66.media.tumblr.com/e46871abf93944bc8c4e225aedd9b876/b75c54b9e2048981-fc/s500x750/a607ebb62da9c744086fd6c6ccb06b635ffbe962.png)
>>>  6. Paste the temporary file of ***CUDAVisualStudioIntegration*** to the PATH ***C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V140\BuildCustomizations***
>>>>![BuildCustomizations](https://66.media.tumblr.com/3068a23d10b043953e12e2305fc4efc7/b75c54b9e2048981-ac/s500x750/343d22e03e52e5fa4aab7ffffc870fa1767c7aa0.png)
>>>  7. Open **Visual Studio 2015** and create a new project
>>>> ![CreateNewProject](https://66.media.tumblr.com/0ecd256f2d30fad1eab26b4722c5d392/b75c54b9e2048981-7a/s500x750/4ab19ff97f36e2a4017c2c56af7738d8663d9a13.png)

>>>  NVIDIA CUDA is now installed at **Visual Studio 2015** successfully.
>>>> ![NVIDIA_CUDA_VS15](https://66.media.tumblr.com/24c3af19bfe90885437881506e801116/b75c54b9e2048981-89/s500x750/35a7753c084842ac4bf2c908e44ab96b471f5c00.png)
* **WGET**:https://www.gnu.org/software/wget/
