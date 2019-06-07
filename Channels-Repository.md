This is a list of known modules for EH Forwarder Bot compatible with version 2.

Feel free to add new modules to the list.

# Master Channels
* **EFB Telegram Master Channel (ETM)**  
  Author: [Eana Hufwe]  
  Channel ID: `blueset.telegram`  
  Link: https://github.com/blueset/efb-telegram-master

# Slave Channels
* **EFB WeChat Slave Channel (EWS)**  
  Author: [Eana Hufwe]  
  Channel ID: `blueset.wechat`  
  Link: https://github.com/blueset/efb-wechat-slave
* **EFB Facebook Messenger Slave Channel (EFMS)**  
  Author: [Eana Hufwe]  
  Channel ID: `blueset.fbmessenger`  
  Link: https://github.com/blueset/efb-fb-messenger-slave
* **EFB QQ Slave Channel**  
  Author: [Milkice]  
  Channel ID: `milkice.qq`  
  Link: https://github.com/milkice233/efb-qq-slave

# Middlewares
* **EFB GPG Middleware**  
  Author: [Eana Hufwe]  
  Middleware ID: `blueset.gpg`  
  Link: https://github.com/blueset/efb-gpg-middleware
* **EFB Filter Middleware**  
  Author: Zhishan Zhang  
  Middleware ID: `zhangzhishan.filter`  
  Link: https://github.com/zhangzhishan/efb-filter-middleware
* **EFB MsgBlocker Middleware**  
  Description: Manage filters and block some types of messages.  
  Author: catbaron  
  Middleware ID: `catbaron.message_blocker`  
  Link: https://github.com/catbaron0/efb-msg_blocker-middleware
* **EFB Sticker2Img Middleware**  
  Description: Convert stickers/png/gif to jpeg image.   
  Author: catbaron  
  Middleware ID: `catbaron.sticker2img`  
  Link: https://github.com/catbaron0/efb-sticker2img-middleware
* **EFB LinkPreview Middleware**  
  Description: Generate link preview for the first url in a message.   
  Author: catbaron  
  Middleware ID: `catbaron.link_preview`  
  Link: https://github.com/catbaron0/efb-link_preview-middleware
* **EFB VoiceRecog Middleware**  
  Description: Recognize content of voice messges.   
  Author: catbaron  
  Middleware ID: `catbaron.voice_recog`  
  Link: https://github.com/catbaron0/efb-voice_recog-middleware
* **EFB SearchMessage Middleware**  
  Description: Search message in chat history by key words (for Chinese).   
  Author: catbaron  
  Middleware ID: `catbaron.search_msg`  
  Link: https://github.com/catbaron0/efb-search_msg-middleware

[Eana Hufwe]: https://1a23.com
[Milkice]: https://milkice.me

---

## Scripts and Containers (e.g. Docker)
This is a list of installation scripts that includes EFB and two or more of the modules mentioned above. 

Note that the authors or maintainers of the following resources can be different from those of the modules.

* **[`mikubill/efbwechat`] (Docker image)**  
  Includes: Telegram Master, WeChat Slave  
  Maintained by [mikubill]
* **[`jemyzhang/docker-ehforwarderbot`] (Dockerfile)**  
  Includes: Telegram Master, WeChat Slave  
  Maintained by [JemyZhang]
* **[`vastpeng/Docker-Hub/ehforwarderbot`] (Docker-compose)**  
  Includes: Telegram Master, WeChat Slave, QQ Slave  
  Maintained by [Vast Peng]
* **[`Earth-Online/efb-qq-coolq-docker`] (Docker-compose)**  
  Includes: Telegram Master, QQ Slave  
  Maintained by [地球online]
* **[`bao3/ehforwarderbot2wechat`] (Docker image)**  
  Includes: Telegram Master, WeChat Slave  
  Maintained by [bao3]
* **[`scavin/docker-efbv2`] (Docker image)**  
  Includes: Telegram Master, WeChat Slave  
  Maintained by [scavin]


[`mikubill/efbwechat`]: https://hub.docker.com/r/mikubill/efbwechat
[mikubill]: https://hub.docker.com/u/mikubill
[`jemyzhang/docker-ehforwarderbot`]: https://github.com/jemyzhang/docker-ehforwarderbot
[JemyZhang]: https://github.com/jemyzhang
[`vastpeng/Docker-Hub/ehforwarderbot`]: https://github.com/vastpeng/Docker-Hub/tree/master/ehforwarderbot
[Vast Peng]: https://github.com/vastpeng
[`Earth-Online/efb-qq-coolq-docker`]: https://github.com/Earth-Online/efb-qq-coolq-docker
[地球online]: https://github.com/Earth-Online
[`bao3/ehforwarderbot2wechat`]: https://hub.docker.com/r/bao3/ehforwarderbot2wechat
[bao3]: https://hub.docker.com/u/bao3
[`scavin/docker-efbv2`]: https://hub.docker.com/r/scavin/docker-efbv2/
[scavin]: https://hub.docker.com/u/scavin