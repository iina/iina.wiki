---

- [Get Ready to Translate](#get-ready-to-translate)
- [Add Translations](#add-translations)
  - [1. Add a new localization](#1-add-a-new-localization)
  - [2. Translate files](#2-translate-files)
  - [3. Check Your Translation Automatically](#3-check-your-translation-automatically)
  - [4. Test your translations (Advanced)](#4-test-your-translations-advanced)
- [Submit Your Work](#submit-your-work)
- [Update Translations](#update-translations)
  - [1. Check for newly added keys](#1-check-for-newly-added-keys)
  - [2. Translate added keys](#2-translate-added-keys)

---

First of all, thank you for being interested in IINA! If you want to contribute and localize this project in your language, please follow the instructions below.

## Get Ready to Translate

#### 1. Fork IINA at GitHub and clone **your** fork

For full `git clone` or GitHub Desktop usage, please refer to [[Build the Project]].

#### 2. Create a new branch for your localization

Create a new branch from latest `develop`, and its name should indicate your language.

* If you are using git:
```sh
git checkout -b <branch_name> develop
```
* If you are using GitHub desktop:

Type your branch name and create a new branch based on develop.

![new branch](http://i.imgur.com/4hIzZ2C.png)

#### 3. Build the app

Please refer to [[Build the Project]] and get ready to build the app.

## Add Translations

### 1. Add a new localization

![new language](http://i.imgur.com/nf5yPf6.png)

Then press `Finish` directly. Xcode will create a localized copy for each localizable file in the project. If you see a disclosure triangle (▶︎) next to a file in the navigation panel, then it is localizable, and you can check localized versions by clicking it. **Typically, `xib`, `strings` and `Contribution.rtf` files are needed to be localized**.

#### 2. Translate files

![add translations](http://i.imgur.com/FxRSgg9.jpg)

- _XIB files_

  There should be several `.strings` files under each `.xib` file. Choose the one in your language and change English expressions in the file into your language.

  You can copy an Object ID, e.g. `eCe-SS-Wlj` and search it in `.xib` files using <kbd>⌘+F</kbd> to find the actual object in UI.

- _Strings files_

  All `.strings` files should also be translated. Please refer to the English(Base) version.

  Please take extra care for format strings like "%@" and "%d". **IINA will crash on incorrect format strings**.

- _Contribution.rtf_

  This file will be displayed in About window. It's up to you to translate the GPLv3 statement, but please also keep the English one as it's the only official version.

Please add your Email or github account name in your `Contribution.rtf` too.

#### 3. Check your translation Automatically

Starting from 1.0, [IINA Translation Utility](https://github.com/iina/iina-translation-utility) is the recommended way to check for errors or missing keys.

> Before 0.0.15, IINA included a script to check whether you missed anything, or probably made any mistake. If you want to utilize it, please firstly [add your language in the script](https://github.com/lhc70000/iina/blob/develop/other/check_translation.swift#L45), and then under project **root folder**, run

```sh
swift other/check_translation.swift
```

> You may submit the updated `check_translation.swift` together in your pull request.

#### 4. Test your translations (Advanced)

**Build and run** the app and see whether everything is displayed properly. Please make sure the preference panel will resize automatically and smoothly for wider content.

## Submit your work

#### 1. Commit your work and push to your branch
* For git:
```sh
git add .
git commit -am "<commit message>"
git push
```
If you have not pushed yet to GitHub
```sh
git push --set-upstream origin <branch_name>
```
* For GitHub Desktop:

Press `Uncommitted Change` tab, edit your summary and description (optional). Then commit to your branch.

![publish](http://i.imgur.com/j8FSxG7.png)
Use `Publish` button to push your work to GitHub.

#### 2. Submit a new pull request for IINA

Go to the main page of IINA on GitHub. GitHub will prompt you to make a Pull Request using your most recent branch. Press `Compare and pull request`.

![pull request](http://i.imgur.com/ByJJc2j.png)

~~Make sure to change the base branch into develop.~~<sup>Now the base branch is already develop.</sup>

## Update Translations

As IINA is updated frequently, please better stay connected and update your translation promptly.

When IINA needs new translation from you, I (@lhc70000) will mention you in github or the _Slack group_. If I can't receive your response in several days, IINA will release a next version with missing translations 😰. Please check the [[Translation Status]] page for progresses, and feel free to update obsolete translations.

Before starting work, please make sure your branch is up-to-date with the `develop` branch.

#### 1. Check for newly added keys

Now the recommended way to update translations is [IINA Translation Utility](https://github.com/iina/iina-translation-utility).

> Sadly, Xcode is unable to update an existing `strings` file, so you must update the file manually. For big changes, please consider recreating the translation file or using other tools.

> Usually, I'll provide you newly added keys, but you're recommended to [check missing keys](#3-check-your-translation-automatically-advanced) by yourself.

#### 2. Translate added keys

For `xib` files, please just append lines in the `strings` file in the same format. E.g. for key `eCe-SS-Wlj`, your should add
```
eCe-SS-Wlj.title = "Your translation";
```

You can also search this ID in the corresponding xib file to find the actual UI component.
