# 使用PIP
1. pip安装：`pip install openlist-ani`
2. 在目录下新建一个`config.toml`配置文件，参考以下内容，完成你的配置文件，详细配置可见项目根目录下的`config.toml.example`以及[配置说明](https://github.com/TwooSix/Alist-MikananiRss/wiki/%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)

```yaml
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
3. 启动程序：`python -m openlist-ani`
4. [可选] 启动AI助理机器人：`python -m openlist-ani-assistant`