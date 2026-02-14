1. 选择你的运行目录，在你的目录下新建一个`config.toml`文件，一个`data`文件夹
2. 参考以下内容，完成你的配置文件，详细配置可见项目根目录下的`config.toml.example`以及[配置说明](https://github.com/TwooSix/Alist-MikananiRss/wiki/%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)
```
[rss]
urls = ["RSS订阅链接"]

[openlist]
url = "http://localhost:5244" # 修改为你的openlist访问链接
token = "" # 修改为你实际的token，可在"设置-其他-令牌"中找到
download_path = "/PikPak/Anime" # 修改为你的实际路径
offline_download_tool = "QBITTORRENT" # 修改为你实际的离线下载工具

[llm]
openai_api_key = "" # 你的实际api-key
openai_base_url = "https://api.openai.com/v1"
openai_model = "gpt-4o" # 推荐gemini-flash-3

[assistant]
enabled = false  # Enable/disable assistant module
max_history_messages = 10  # Maximum number of conversation history messages to keep

# Telegram assistant configuration (required if assistant is enabled)
# 如果需要启用助理功能，则取消以下注释，并填写你实际的bot_token和uuid
# [assistant.telegram]
# bot_token = ""  # Telegram bot token from @BotFather
# allowed_users = []  # List of allowed Telegram user IDs (empty = allow all)
```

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