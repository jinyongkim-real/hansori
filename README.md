# Hansori Website

Public pages for the Hansori Android app: introduction, privacy policy and support. Static HTML and CSS only. This repository does not contain app source code or signing keys.

| Page | Address |
| --- | --- |
| Home | https://jinyongkim-real.github.io/hansori/ |
| Privacy Policy (English) | https://jinyongkim-real.github.io/hansori/privacy/ |
| Privacy Policy (Korean) | https://jinyongkim-real.github.io/hansori/privacy/ko/ |
| Support | https://jinyongkim-real.github.io/hansori/support/ |

Questions: https://github.com/jinyongkim-real/hansori/issues (public, so please do not post personal information).

## app-ads.txt

`app-ads.txt` in this repository is served at `https://jinyongkim-real.github.io/hansori/app-ads.txt`. That address alone is not enough for AdMob. AdMob uses only the host name of the developer website on the store page and looks for the file at the root of the host:

`https://jinyongkim-real.github.io/app-ads.txt`

A project site cannot serve that address. The same one-line file still has to be added at the root, either through a separate `jinyongkim-real.github.io` repository with GitHub Pages or on a custom domain. Compare the line with the one shown in the AdMob console first. See [Set up an app-ads.txt file](https://support.google.com/admob/answer/9363762).

## Editing

- Keep the English and Korean policies in step, and change the date in both.
- Check the policy against the app whenever the app's permissions, SDKs or storage change.
- The pages load nothing from other sites: no scripts, web fonts or analytics.
- When the app is released, replace the "no download link yet" sentences on the home page.
