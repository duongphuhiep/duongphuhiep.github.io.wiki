I also tried Atom, Bracket. Atom extensions are rich, but got serious performance problem on Windows (at the time of the test)

Anyway, [Sublime Text] \(ST) and [Visual Studio Code] \(VC) perform good on both Windows and Linux. 
* [ST] is richer in term of extension. 
* But [VC] is the MUST for C# developers outside Windows. In addition, some [VC] extensions (eg. Advance New File) are nicer than its [ST] equivalent. 

# [ST] - Show the command

[Source](http://stackoverflow.com/a/18882121/347051)

Sometimes we execute a command via `Ctrl+Shift+P` and we want to assign a shortkey to it. We'll have to find out what is this command.

1. Open Console `Ctrl+``
2. Activate commands log: `sublime.log_commands(True)`


# Sync Settings

I use several PCs (at office and at home, while travelling). The settings of my [ST] and [VC] are synchronizd on [gist.github.com](https://gist.github.com/)

Step 1) You'll have to generate the access token, give it to your [ST] / [VC] to authorize them to archive your settings on gist:
- Go to https://github.com/settings/tokens
- Generate a Github Gist Access token: `my secret`

Step 2) 
* for [ST]: Install [Sync Settings Package](https://packagecontrol.io/packages/Sync%20Settings). 
* for [VC]: install [code-settings-sync](https://marketplace.visualstudio.com/items?itemName=Shan.code-settings-sync) package then

Read the documentation to know the details, basically you will have to
- Upload your setting the first time, so that it will create a new `gist` and give you the `gist_id`.
- Go to other PC give the `gist_id` to the extension and tell it to download the settings. 
- You can have several settings store on several `gist` (eg: 1 setting for PHP, 1 setting for Golang..)
- You can check the `gist` content by combining the `gist_id` with your `gist.github.com` URL. Eg:
  ```
https://gist.github.com/duongphuhiep/cf0c570670548704d39b04ef50fabb32
  ```

Here is my configuration

[ST] - `SyncSettings.sublime-settings`:
```
{
    "access_token": "my secret",
    "gist_id": "cf0c570670548704d39b04ef50fabb32" //for PHP
}
```

[VC] - `syncSetting.json`:
```
{
    "Token":"my secret",
    "Gist":"ceb2a944d78ed9ea2a0887196c1be3fc"
}
```

Step 3) I used the [FiraCode font](https://github.com/tonsky/FiraCode) which is not on other PC, so that I will have to install it

My other `gist_id`:

- Sublime / Steroid (Ubuntu): `cf0c570670548704d39b04ef50fabb32`
- Sublime / LemonWay (Windows): `fbebcdbd4a7a087ef5869d8c1ae11231`
- Code / Steroid (Ubuntu): `ceb2a944d78ed9ea2a0887196c1be3fc`


[Sublime Text]: https://www.sublimetext.com/3
[ST]: https://www.sublimetext.com/3
[Visual Studio Code]: https://code.visualstudio.com/
[VC]: https://code.visualstudio.com/
