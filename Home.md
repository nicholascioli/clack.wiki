Welcome to the clack wiki!

# Inspiration

After reading about the [blatant disregard of privacy](https://www.reddit.com/r/videos/comments/fxgi06/not_new_news_but_tbh_if_you_have_tiktiok_just_get/fmuko1m/?utm_medium=android_app&utm_source=share) and [data-mining tendencies](https://docs.google.com/document/d/1QEyWqAiTE_5xzCs_X3tjDCQxMvWWtntdJnhBOjtP9Qg/edit) of the official TikTok app, I felt that I needed to do something to help curb this issue. In my opinion, the best option would be to encourage everyone to stop using the app entirely, but my experience has been that people tend to rationalize the security issues away as either being "too paranoid" or "something that every app does nowadays." And unless [Microsoft buys TikTok](https://www.forbes.com/sites/greatspeculations/2020/08/04/why-does-microsoft-want-to-buy-tiktok/) and moves the US market to their own servers, there is no good alternative that also protects non-US countries from this spyware.

So barring those limitations, I decided that this would be a good time to learn a new mobile framework - [Flutter](https://flutter.dev/) - and help lessen the use of the official TikTok app.

**Disclaimer: This only protects you from any spyware that may have been in the original TikTok app. Any and all activity that you do on TikTok's servers (such as watching/liking videos, commenting, and/or messaging other users) is still subject to data harvesting and privacy violations.**

# Limitations

* Not all features are implemented.
  * Most of the functionality is thanks to the work of various [open](https://github.com/tikstock/tiktok-app-api) [source](https://github.com/avilash/TikTokAPI-Python) [TikTok](https://github.com/archimendus/Repox) [APIs](https://github.com/szdc/tiktok-api) along with some slight reversing. As such, the list of features is limited by these reversing efforts and are dependent on these endpoints not changing.
* Not all of the app is Open Source.
  * While the entire code-base is available to view, a [certain component](https://github.com/nicholascioli/clack/blob/master/js/acrawler.js) is taken directly from TikTok's web service and used to sign the endpoint URLs so that they are valid. Sadly, this file is obfuscated JavaScript, and is thus run in a private, non-permanent webview. While precautions are taken to ensure that this code is sandboxed, no guarantees can be made as to what it does in the background. (Note: This process of downloading and executing obfuscated JavaScript is the default procedure used by the official app)
* This app should work on iOS
  * I don't personally own either an iOS device or a MacOS laptop, so I can't test it on that platform. However, Flutter is cross-platform and this project does not use any platform-specific flutter packages.

# How to install

You can either download the latest release (for android) from [the Releases page](https://github.com/nicholascioli/clack/releases), or build the app yourself by running the following:

```bash
git clone https://github.com/nicholascioli/clack
cd clack
flutter build
```

The generated app should then be located in `build/app/outputs`.