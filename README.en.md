# ![Ikis.bot](.github/media/cover.svg)

[Русский](README.md) · **English**　 |　 **[Windows releases ↗](https://github.com/094ikis09/ikis-bot-releases/releases)**

Ikis.bot helps you run a Twitch stream. It can post a link when a viewer types a command, welcome a raid, or count how often viewers redeem “Hydrate” during a stream. Pick a starter rule, edit the reply, and test it before going live. You can also connect an overlay to OBS.

## Download for Windows

Open the [releases page](https://github.com/094ikis09/ikis-bot-releases/releases), choose a version, and download the file ending in `_x64-setup.exe` under **Assets**. If the list is empty, the first installer is still pending. To hear when it’s out, select **Watch → Custom → Releases** at the top of the repository page.

## Try the `!tg` command

1. Install Ikis.bot on Windows x64. The app requires the Microsoft Edge WebView2 Runtime.
2. Open **Twitch Channel** and sign in as the broadcaster. If you want replies to come from a separate bot account, connect that account too.
3. In **Start & Recipes**, choose **!tg — Social link command**. Replace the example link in the editor with yours. The default sender is **Channel Bot**. If you signed in only as the broadcaster, select **Broadcaster** as the sender.
4. Test the reply in the editor, then type `!tg` in Twitch chat. Your link should appear in the reply.

![Starter recipes in Ikis.bot for a social link, a Bits reaction, a reward counter and a moderator shoutout](.github/media/recipes-en.png)

## Bring your existing rules

In **Import & Export**, open a `.sb` file or paste a Streamer.bot export string. Review the items that will be added or replaced, then confirm. New and replaced commands stay off until you enable them in **Channel Rules**.

Your rules, settings and history are saved on this computer. Open **Settings** to check for updates or switch between English and Russian.
