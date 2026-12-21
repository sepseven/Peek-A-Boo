# Peek-A-Boo! 1.0 · User guide

[Overview](README.md) · [Get the shortcut](https://www.icloud.com/shortcuts/97aa11a375d44ae787e8658bfd6c6d33) · [RoutineHub](https://routinehub.co/shortcut/27375/)

## Setup

1. Install Apple Shortcuts and [Scriptable](https://scriptable.app/). For X, install [a-Shell mini](https://apps.apple.com/app/id1543537943) and open it once so iOS creates its Documents folder.
2. On your iPhone, open [Peek-A-Boo! 1.0 on iCloud](https://www.icloud.com/shortcuts/97aa11a375d44ae787e8658bfd6c6d33). Review the actions and tap **Add Shortcut**. If you already have a copy, choose **Keep Both** to preserve it when prompted.
3. Try a public post you own first. Review iOS prompts for Photos, network domains, Scriptable and, for X, a-Shell mini and its folder.

## Save a post or Reel

In Instagram or X, open the post’s share menu. Use the iOS Share Sheet and choose **Peek-A-Boo!**. If the app only offers a link, copy it and run **Download from Clipboard** in Shortcuts.

- **Download All** saves the available carousel items.
- **Select Media** opens an image picker. Tap one or more tiles and confirm. A video tile saves the video. Cancel to leave without saving. If a preview fails, selection stops so you never have to guess an item number.
- For a Reel, **Media Only** saves the video. Caption and thumbnail choices appear when supplied by Instagram. Copying a caption replaces your clipboard contents.

Find the results in Photos under **Recently Saved**. If sorted by capture date, X videos may appear under the original post date. Long videos or streams may open a-Shell mini. Let processing finish.

## Browse Instagram Stories

1. Run **Browse Instagram Stories** from Shortcuts. Scriptable opens the website. Viewing may count as a view.
2. Open the specific Story. Tap **Share → Share URL → Copy**.
3. **Close the browser with ×.** Copying alone leaves the shortcut waiting.
4. Confirm the new link. Cancel if you did not copy one. A profile, feed or Highlight link will not work.

If offered, **Photo Only** saves a still. This may be a video frame. Music availability depends on the media Instagram supplies.

## Social Accounts

Run the shortcut directly and choose **Social Accounts → X** or **Social Accounts → Instagram**. This checks the website session in Scriptable. Signing in to the native app or Safari alone may leave this session signed out.

| Status | Next step |
| --- | --- |
| Connected | Choose **Done**. A session does not guarantee access to every post. |
| Sign-in Required | Choose **Sign In**, use the official website and close the browser when finished. |
| Unable to Verify | Try **Check in Scriptable**. A changed page or network issue can prevent detection. |

**Sign Out** may affect other scripts using the same web session. Confirm on the platform website.

## Privacy and permissions

Links and media requests go to the relevant platform and its delivery networks. Scriptable handles website sessions locally. The X lookup uses session information to make requests to X. No account credentials are attached to feedback. Only use links and media you have permission to save.

Clipboard reads occur when you request a clipboard download or confirm the copied Story link. X processing uses temporary files in a-Shell mini. An interruption can leave files beginning with `pab_` there.

Shortcuts may mark **Run Inline Script** as deprecated in the editor. Version 1.0 uses it for background lookups and previews. If a run actually fails, include the error text in your report after removing personal details.

## Help and feedback

Open **Help & Feedback** for Quick Start, User Guide, Report a Bug, Suggest a Feature or Credits. Contact [@sepseven via GitHub Issues](https://github.com/sepseven/Peek-A-Boo/issues). Reports are public. Include your versions, steps and expected result. Never post passwords, cookies, session tokens, private posts or unredacted screenshots.

The X integration builds on [HiRes Twitter by gluebyte](https://routinehub.co/shortcut/7912/). [Credits](CREDITS.md)
