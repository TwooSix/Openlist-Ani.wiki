# TODO
大概步骤如下(感觉设计的不是很好，后面可能会改)：
1. 在`bot/`文件夹下实现新的bot类，基类为`BotBase`
2. 在`bot/bot_base.py/BotBase`下实现创建bot实例的代码
3. 在`common/initializer.py/init_notification_bots`下实现读取config内容并创建bot实例的代码
4. 修改`example_full.yaml`配置示例
5. 添加单元测试