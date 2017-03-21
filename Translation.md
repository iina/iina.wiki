If you want to contribute and localize this project in your language, please follow the instructions below.

## Get Ready to Translate

### 1. Fork IINA at GitHub and clone **your** fork
For full `git clone` or GitHub Desktop usage, please refer to [[Build the Project]].

### 2. Create a new branch for your localization
Decide the name of the new branch. The name should indicate your language.
* If you are using git:
```sh
git checkout -b <branch_name> develop
```
* If you are using GitHub desktop:

Type your branch name and create a new branch based on develop.

![new branch](http://i.imgur.com/4hIzZ2C.png)

### 3. Build the app
Please refer to [[Build the Project]] and get ready to build the app.

## Add translations
### 1. Add a new localization
![new language](http://i.imgur.com/nf5yPf6.png)

Then press `Finish` directly.

### 2. Add translations
![add translations](http://i.imgur.com/FxRSgg9.jpg)

There should be several `.strings` files under each `.xib` file. Choose the one in your language and change English expressions in the file into your language.

You can copy the IDs (Object ID) and search them in `.xib` files to know where and how do the words present to users

### 3. Test your translations
Run the app and see whether everything is displayed properly. Please make sure the preference panel will resize automatically and smoothly for wider content.

## Submit your work
### 1. Commit your work and push to your branch
* For git:
```sh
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

### 2. Submit a new pull request for IINA

Go to the main page of IINA on GitHub. GitHub will prompt you to make a Pull Request using your most recent branch. Press `Compare and pull request`.

![pull request](http://i.imgur.com/ByJJc2j.png)

Make sure to change the base branch into develop.

## Localization Status

|Language|Progress|Translator|
|---|---|---|
|English|v0.0.6|@lhc70000|
|Simplified Chinese|v0.0.6|@lhc70000|
|Traditional Chinese|v0.0.6|@LEOYoon-Tsaw|
|French|v0.0.5|@Solaarmoon @superzazu @metacosm|
|German|v0.0.5|@shilch|
|Italian|v0.0.5|@cgand|
|Korean|v0.0.6|@darkbrow|
|Polish|v0.0.6|(email)|
|Russian|v0.0.7|(pending)|
|Ukrainian|v0.0.7|(pending)|