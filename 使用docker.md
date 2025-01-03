1. 选择你的运行目录，在你的目录下新建一个`config.yaml`文件，一个`data`文件夹，(如启用remap功能，需要同样新建一个`remap.yaml`文件)
2. 完成你的配置文件，详见[配置说明](https://github.com/TwooSix/Alist-MikananiRss/wiki/%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)
3. 复制以下命令，将其中的路径修改为你的实际路径，运行docker: 
    ```
    docker run -d \
    --network host \
    -v /path/to/config.yaml:/config.yaml \
    # -v /path/to/remap.yaml:/remap.yaml \ # 若启用remap，则取消该行注释
    -v /path/to/data:/data \
    twosix26/alist-mikananirss:latest
    ```

注意，在docker中启用remap功能，请不要自定义`config.yaml`中的`remap.cfg_path`字段，否则会找不到配置文件