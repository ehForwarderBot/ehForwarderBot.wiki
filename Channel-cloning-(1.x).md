Channel cloning is an unsupported feature of EFB, compatible since version 1.3.2.

It is possible to clone one of the existing official slave channels to log-in more accounts of the same platform. What you need to do is to extend the channel class, and assign it a different name, emoji and ID.

For example, to clone _EFB WeChat Slave_, you can create a new file called `plugins/ews_clone.py`:

```python
from plugins.eh_wechat_slave import WeChatChannel

class EWS2(WeChatChannel):
    channel_name = "EWS Clone"
    channel_emoji = "💭"
    channel_id = "eh_wechat_slave_clone"
```

And add the new channel to our `config.py`

```python
# ...
slave_channels = [('plugins.eh_wechat_slave', 'WeChatChannel'),
                  ('plugins.ews_clone', 'EWS2')]
# ...
```

By extending the channel instead of copying it, you can still have all the updates applied for both channels, and little conflict for git VCS.