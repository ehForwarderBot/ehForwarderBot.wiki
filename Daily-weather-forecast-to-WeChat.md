> Based on EFB 1.x

## TO:
Send a message of tomorrow's weather forcast of a specifield city to a person or a group on Wechat automatically.  
For instance, your family members 😄.  
  
BY: [@oyrx](https://github.com/oyrx)
  
## Usage:
### 1. Prepare your environment:  
- Python3\*: [Release](https://www.python.org/download/releases/3.0/)  
- EFB\*: [Github](https://github.com/blueset/ehForwarderBot)  
- **Pytg**: [Github](https://github.com/luckydonald/pytg) or just using pip: `pip install pytg`  
- **Telegram-cli**: [Github](https://github.com/vysheng/tg) Believe or not, it's a little fussy 😅.   
  
\* _These marked items shoud be satisfied when you installing your [EFB](https://github.com/blueset/ehForwarderBot), don't bother to do them again._  
  
### 2. Link your group
To create a tunnle bewteen Wechat&Telegram.  
- Chat with your EFB bot on telegram, send message as:  
`/link CONTACT_NAME`  
- Send and choose a group to link. You may create one before this.  
_More introduction, check here:_ [_EFB Telgram Master - Document_](http://ehforwarderbot.readthedocs.io/en/stable/ETM/#usage)  
  
### 3. Weather.py
Create a Python document by using:
`vi /root/weather.py`
Variables should be defined:   
`{YOUR_OWN_API_TOKEN_HERE}`_(You could get your own API token here: [Thinkpage](http://thinkpage.cn/))_, `{YOUR_OWN_LOCATION}`_(eg: beijing)_ and `{YOUR_LINKED_GROUP_NAME}`_(nickname, eg: 家)_  
```
#! /usr/bin/python
# -*- coding: utf-8 -*-
"""
Requirements: EFB, pytg, telegram-cli and a token used to get weather.
You could get your own API token here: http://thinkpage.cn/
"""

import json
from urllib import request
from pytg import Telegram
tg = Telegram(
    telegram="/usr/bin/telegram-cli",
    pubkey_file="/etc/telegram-cli/server.pub")
receiver = tg.receiver
sender = tg.sender

with request.urlopen('https://api.thinkpage.cn/v3/weather/daily.json?key={YOUR_OWN_API_TOKEN_HERE}&location={YOUR_OWN_LOCATION}&language=zh-Hans&unit=c&start=0&days=2') as f:
    data = f.read().decode('utf-8')
    jsondata = json.loads(data)
    msgStr = '明天是' + jsondata["results"][0]["daily"][1]["date"] + '，' + jsondata["results"][0]["location"]["name"] + '的天气状况是' + jsondata["results"][0]["daily"][1]["text_day"] + '，' + '最高温度' + jsondata["results"][0]["daily"][1]["high"] + '摄氏度，最低温度' + jsondata["results"][0]["daily"][1]["low"] + '摄氏度。'
    sender.send_msg("{YOUR_LINKED_GROUP_NAME}", msgStr)
```  
  
### 4. Creat a crontab  
To run this script automatically.  
- Input this command to create a cron misssion 😎 :  
`crontab -e`  
- Give it permissions:  
`chmod +x /root/weather.py`  
- Press key `I` to change to INSERT MODE and edit:  
`0 20 * * * /root/weather.py`  
- Press key `ESC` to exit INSER MODE and input `wq` and press `Enter` to SAVE&QUIT.  
  
Finished, enjoy!  
