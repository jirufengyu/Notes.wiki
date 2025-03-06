AutoModelForCausalLM.from_pretrained("/mnt/data/xurongtao/hf_cache/microsoft/Magma-8B")报错找不到本地路径，可能是因为他调用的一个模型找不到路径，比如说用了ConvNext，需要另外下载。
如果在huggingface的文件夹中有python文件，可以直接进去修改