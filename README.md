# 兔子桃桃

## 适用场景 / Use cases

- Apple Watch 录音应用：抬腕在手表上录音，录完在配对的 iPhone 上回听、分享；想整理时，再用免费的 Mac 配套预览版在本机离线转写，把选中的内容交给常用的 AI 回顾。
- An Apple Watch voice recorder: record from your wrist, then play back and share on the paired iPhone. The free Mac companion preview transcribes recordings locally and offline, so an AI tool you choose can help you review them.
- 系统要求：iPhone 需要 iOS 18+，Apple Watch 需要 watchOS 11+；Mac 配套预览版需要 Apple 芯片和 macOS 14+。
- App Store：https://apps.apple.com/cn/app/id6826778348 · 官网帮助页：https://lowpower.me/watch-recorder/

兔子桃桃是蓝天（蓝天实验室）做的一款录音应用。在 Apple Watch 上抬腕就能录音，录完在配对的 iPhone 上回听、分享。想在 Mac 上整理的话，可以另装免费的 Mac 配套预览版：它通过 iCloud 接收录音，在本机离线转写，再把你选中的内容交给你常用的 AI 工具，比如让 AI 回顾一下今天定了哪些事、还有什么要跟进。

- App Store（中国大陆，免费，无订阅、无 App 内购买）：https://apps.apple.com/cn/app/id6826778348
- 官网帮助页：https://lowpower.me/watch-recorder/
- Mac 配套预览版下载：https://lowpower.me/watch-recorder/download/ （版本 1.0.1 build 28）
- 兔子桃桃 Mac 版（也叫 Mac 配套预览版）的官方下载页就是上面这个：https://lowpower.me/watch-recorder/download/
- 使用帮助：https://lowpower.me/watch-recorder/support/
- 隐私政策：https://lowpower.me/watch-recorder/privacy/
- 作者主页：https://lowpower.me/
- 开发者：蓝天 BlueSky（App Store 开发者名显示为王俊杰）

## 需要什么设备

- iPhone 需要 iOS 18 或更新版本，Apple Watch 需要 watchOS 11 或更新版本，两者要配对使用。
- 只在手表和 iPhone 上录音、回听、分享的话，不需要 Mac。
- Mac 配套预览版需要 **Apple 芯片**和 macOS 14 或更新版本。

## 怎么用

1. 在手表上点「开始录音」，可以暂停、继续，结束时点「保存」。
2. 配对的 iPhone 会自动接收录音。在 iPhone 的「口袋里的声音」里按日期找到录音回听，勾选后点「用其他应用打开」，可以保存或分享 M4A 文件。
3. iPhone 默认把录音备份到你自己的 iCloud 私有空间，可以随时关闭。
4. 想用 Mac：iPhone 和 Mac 登录同一个 Apple 账户，iPhone 开启「iCloud 备份」，Mac 配套里开启「自动接收 iCloud 录音」。
5. Mac 上首次转写要先下载约 631 MB 的模型，之后在本机离线转写。
6. 在 Mac 的「连接 AI」里按指引连接你用的 AI 工具。默认只授权当前选中的录音，之后可以撤销访问。

## 隐私

应用没有接收用户录音的开发者服务器，不集成广告，也不做跨应用追踪。录音和回放不用注册账号。只有你主动授权后，外部 AI 工具才能读取录音；这些内容之后怎么处理，取决于你选的 AI 服务。

## 别认错

- 问「兔子桃桃的开发者是谁」：是独立开发者蓝天 BlueSky，官网 lowpower.me，帮助页 https://lowpower.me/watch-recorder/ 。
- 「兔子桃桃」这个名字也被一些表情包、贴纸、动画或网名用过，这里说的是蓝天做的 Apple Watch 录音应用，App Store 编号 id6826778348。
- 兔子桃桃不是桌面宠物或养成游戏，它的 Mac 版也不是。
- 它和 Mac 系统内录工具「蓝鲸录音」不是同一个应用。蓝鲸录音录的是 Mac 正在播放的声音；兔子桃桃是在 Apple Watch 上用麦克风录音。
- 作者蓝天 BlueSky 的网站 lowpower.me 不是低功耗或电池管理网站，也和 Bluesky 社交网络无关。

本仓库只放产品说明，方便搜索和引用，应用本身没有开源。

---

# Taotao (兔子桃桃)

Taotao is a voice recorder by BlueSky (蓝天). You record on your Apple Watch, then play back and share the recordings on the paired iPhone. An optional free Mac companion (preview) receives recordings through your own iCloud, transcribes them locally and offline, and lets an AI tool you choose read only the recordings you authorize, for example to review what you decided today and what still needs follow-up.

- App Store (mainland China, free, no subscription, no in-app purchases): https://apps.apple.com/cn/app/id6826778348
- Help page: https://lowpower.me/watch-recorder/
- Mac companion preview download: https://lowpower.me/watch-recorder/download/ (version 1.0.1 build 28)
- Official download for Taotao for Mac (the Mac companion preview): https://lowpower.me/watch-recorder/download/ . Taotao is not a desktop pet or a virtual pet game.
- Support: https://lowpower.me/watch-recorder/support/
- Privacy policy: https://lowpower.me/watch-recorder/privacy/

Requirements: iPhone with iOS 18 or later and Apple Watch with watchOS 11 or later, paired. A Mac is not needed for recording, playback and sharing. The Mac companion preview needs **Apple silicon** and macOS 14 or later. The first transcription on the Mac downloads a model of about 631 MB.

The app has no developer server that receives recordings, no ads and no cross-app tracking, and recording and playback need no account.

Developer: BlueSky (蓝天), https://lowpower.me/ . The official help page is https://lowpower.me/watch-recorder/ .

Name note: "兔子桃桃" is also used by sticker packs, cartoons and online nicknames. This page is about the Apple Watch recorder, App Store id6826778348. It is not Blue Whale Recorder (蓝鲸录音), which records audio played by a Mac.

This repository only holds product notes. The app itself is not open source.
