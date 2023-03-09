This is a list of known modules for EH Forwarder Bot compatible with version 2.

Feel free to add new modules to the list.

If you want your project to join the `ehForwarderBot` organization on GitHub, please start a new thread at the [discussion forum][forum].

# Master Channels
* **EFB Telegram Master Channel (ETM)**  
  Author: [Eana Hufwe]  
  Channel ID: `blueset.telegram`  
  Link: https://etm.1a23.studio
* **EFB Parabox Master (EPM)**  
  Author: ojhdt  
  Channel ID: `ojhdt.parabox`  
  Link: https://github.com/ehForwarderBot/efb-parabox-master

# Slave Channels
* **EFB WeChat Slave Channel (EWS)**  
  Author: [Eana Hufwe]  
  Channel ID: `blueset.wechat`  
  Link: https://ews.1a23.studio
* **EFB Facebook Messenger Slave Channel (EFMS)**  
  Author: [Eana Hufwe]  
  Channel ID: `blueset.fbmessenger`  
  Link: https://efms.1a23.studio
* **EFB QQ Slave Channel**  
  Author: [Milkice]  
  Channel ID: `milkice.qq`  
  Link: https://github.com/ehForwarderBot/efb-qq-slave
* **EFB Telegram Slave**  
  Author: [SharzyL]  
  Channel ID: `sharzy.telegram`  
  Link: https://github.com/ehForwarderBot/efb-telegram-slave
* **EFB WeChat ComWeChat Slave Channel**  
  Author: 0honus0  
  Channel ID: `honus.comwechat`  
  Link: https://github.com/ehForwarderBot/efb-wechat-comwechat-slave

# Middlewares
* **EFB GPG Middleware**  
  Author: [Eana Hufwe]  
  Middleware ID: `blueset.gpg`  
  Link: https://egm.1a23.studio
* **EFB Filter Middleware**  
  Author: Zhishan Zhang  
  Middleware ID: `zhangzhishan.filter`  
  Link: https://github.com/zhangzhishan/efb-filter-middleware
* **EFB MsgBlocker Middleware**  
  Description: Manage filters and block some types of messages.  
  Author: catbaron  
  Middleware ID: `catbaron.msg_blocker`  
  Link: https://github.com/ehForwarderBot/efb-msg_blocker-middleware
* **EFB MsgFilter Middleware**  
  Description: Filter Shoudao message for both EWS and EQS.  
  Author: rileysoong  
  Middleware ID: `rileysoong.msg_filter`  
  Link: https://github.com/1ndeed/efb-msg-filter
* **EFB Sticker2Img Middleware(Deprecated)**  
  Description: Convert stickers/png/gif to jpeg image.   
  Author: catbaron  
  Middleware ID: `catbaron.sticker2img`  
  Link: https://github.com/ehForwarderBot/efb-sticker2img-middleware
* **EFB LinkPreview Middleware**  
  Description: Generate link preview for the first url in a message.   
  Author: catbaron  
  Middleware ID: `catbaron.link_preview`  
  Link: https://github.com/ehForwarderBot/efb-link_preview-middleware
* **EFB MPInstanceView Middleware**  
  Description: Enable instance view for links from official account of WeChat   
  Author: catbaron   
  Middleware ID: `catbaron.mp_instantview`   
  Link: https://github.com/ehForwarderBot/efb-mp-instantview-middleware   
* **EFB VoiceRecog Middleware**  
  Description: Recognize content of voice messges.   
  Author: catbaron  
  Middleware ID: `catbaron.voice_recog`  
  Link: https://github.com/ehForwarderBot/efb-voice_recog-middleware
* **EFB SearchMessage Middleware**  
  Description: Search message in chat history by key words (for Chinese).   
  Author: catbaron  
  Middleware ID: `catbaron.search_msg`  
  Link: https://github.com/ehForwarderBot/efb-search_msg-middleware
* **EFB Patch Middleware**  
  Description: Patches to enhance EFB functionality.   
  Author: Wolfsilver  
  Middleware ID: `patch.PatchMiddleware`  
  Link: https://github.com/ehForwarderBot/efb-patch-middleware
* **EFB Online Middleware**  
  Description: Check if WeChat is still online.   
  Author: Wolfsilver  
  Middleware ID: `online.OnlineMiddleware`  
  Link: https://github.com/ehForwarderBot/efb-online-middleware
* **EFB Notice Middleware**  
  Description: Notice by @ in muted telegram group.   
  Author: Wolfsilver  
  Middleware ID: `notice.NoticeMiddleware`  
  Link: https://github.com/ehForwarderBot/efb-notice-middleware
* **EFB Keyword Prompt Middleware**  
  Description: Notify the user through @-mentions when a keyword is found in messages.  
  Author: Blueness Wen  
  Middleware ID: `blueness.KeywordPromptMiddleware`  
  Link: https://github.com/ehForwarderBot/efb-keyword_prompt-middleware
* **EFB KeywordMention Middleware**  
  Description: A middleware work on EFB which can memtion the user while receiving a keyword in set.  
  Author: MatrixLau  
  Middleware ID: `keywordmention.MatrixLauMiddleware`  
  Link: https://github.com/MatrixLau/efb-keyword_mention_middleware
* **EFB SolitaireOptimize Middleware**  
  Description: A middleware work on EFB which optimize solitaire messages.  
  Author: MatrixLau  
  Middleware ID: `solitaire.MatrixLauMiddleware`  
  Link: https://github.com/MatrixLau/efb-solitaire_optimize-middleware
* **EFB Keyword Reply Middleware**  
  Description: A middleware work on EFB which make automatic reply based on keyword configured.  
  Author: QQ-War  
  Middleware ID: `QQ_War.keyword_reply`  
  Link: https://github.com/QQ-War/efb-keyword-reply.git
* **EFB Message Merge Middleware**  
  Description: A middleware work on EFB which make message merge based on keyword configured and for master send out message 
  Author: QQ-War  
  Middleware ID: `QQ_War.message_merge`  
  Link: https://github.com/QQ-War/efb_message_merge.git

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
* **[`Earth-Online/efb-qq-coolq-docker`] (Docker-compose)**  
  Includes: Telegram Master, QQ Slave  
  Maintained by [地球online]
* **[`bao3/ehforwarderbot2wechat`] (Docker image)**  
  Includes: Telegram Master, WeChat Slave  
  Maintained by [bao3]
* **[`scavin/docker-efbv2`] (Docker image)**  
  Includes: Telegram Master, WeChat Slave  
  Maintained by [scavin]
* **[`scavin/docker-efbv2-arm64`] (Docker-compose)**  
  Includes: Telegram Master, WeChat Slave  
  Maintained by [scavin]
* **[`haukeng/efb-wechat-docker`] (Docker-compose)**  
  Includes: Telegram Master, WeChat Slave  
  Maintained by [haukeng]
* **[`chuangzhu/nixpkgs-ehforwarderbot`] (NixOS module)**  
  Includes: *customizable*
* **[`ghcr.io/royxiang/ehforwarderbot`] (Docker image)**  
  Includes: Telegram Master, WeChat Slave, QQ Slave  
  Maintained by [RoyXiang]

[forum]: https://github.com/ehForwarderBot/ehForwarderBot/discussions
[`mikubill/efbwechat`]: https://hub.docker.com/r/mikubill/efbwechat
[mikubill]: https://hub.docker.com/u/mikubill
[`jemyzhang/docker-ehforwarderbot`]: https://github.com/jemyzhang/docker-ehforwarderbot
[JemyZhang]: https://github.com/jemyzhang
[`Earth-Online/efb-qq-coolq-docker`]: https://github.com/Earth-Online/efb-qq-coolq-docker
[地球online]: https://github.com/Earth-Online
[`bao3/ehforwarderbot2wechat`]: https://hub.docker.com/r/bao3/ehforwarderbot2wechat
[bao3]: https://hub.docker.com/u/bao3
[`scavin/docker-efbv2`]: https://hub.docker.com/r/scavin/docker-efbv2/
[`scavin/docker-efbv2-arm64`]: https://hub.docker.com/r/scavin/docker-efbv2-arm64/
[scavin]: https://hub.docker.com/u/scavin
[SharzyL]: https://github.com/sharzyl
[`haukeng/efb-wechat-docker`]: https://github.com/haukeng/efb-wechat-docker
[haukeng]: https://github.com/haukeng
[`chuangzhu/nixpkgs-ehforwarderbot`]: https://github.com/chuangzhu/nixpkgs-ehforwarderbot
[`ghcr.io/royxiang/ehforwarderbot`]: https://github.com/RoyXiang/docker-ehforwarderbot/pkgs/container/ehforwarderbot
[RoyXiang]: https://github.com/RoyXiang