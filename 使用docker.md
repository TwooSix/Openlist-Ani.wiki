1. 选择你的运行目录，在你的目录下新建一个`config.toml`文件，一个`data`文件夹
2. 参考`config.toml.example`完成你的配置文件，具体可见[配置说明](https://github.com/TwooSix/Alist-MikananiRss/wiki/%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)
3. 复制以下命令，将其中的路径修改为你的实际路径，运行docker: 
```
docker run -d \
  --network host \
  -e ENABLE_ASSISTANT=false \
  -v /path/to/config.toml:/config.toml \
  -v /path/to/data:/data \
  twosix26/openlist-ani:latest
```

若需要启动助理功能，请填写好对应的配置文件后，将`ENABLE_ASSISTANT`置为`true`