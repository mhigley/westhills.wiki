![Screen Shot 2018-02-15 at 11.37.02 AM.png](resources/F619C7F5F5C08C80A78007805CB04710.png =1411x936)

## Plugins

Clicking on the "puzzle block" icon on the left navigation bar of VSCode opens the sidebar and lets you start installing plugins. 

> Note: You can click on any of the icons for various purposes to open and close the sidebar.

Let's type `Autoprefixer` into the search box and install our first plugin. You may have to click the **refresh** button to turn on the plugin.

![Screen Shot 2018-02-15 at 11.37.12 AM.png](resources/72619624D6BC1521282217B837A629EA.png =1411x936)

Now search for the remaining four plugins and install each of those.

> Note: Second level plugins are *automatically* installed as dependencies of first level plugins. It's like getting 10 free plugins for the price of 5!

* Autoprefixer
* Bracket Pair Colorizer
* Live Sass Compiler
  * Live Server
* Angular Essentials
  *  Angular Language Service
  *  Angular v5 Snippets
  *  Angular2-inline
  *  Debugger for Chrome
  *  EditorConfig for VS Code
  *  Path Intellisense
  *  Prettier - Code Formatter
  *  TSLint
  *  Winter is Coming Theme
*  VSCode-Icons

## Settings
The `settings.json` file will need to be placed in the following folders:  
**Windows**: ~/AppData/Roaming/Code/User/settings.json  
**Mac**: ~/Library/Application Support/Code/User/settings.json

Let's add this now.

* Go to [https://github.com/mhigley/vscode-customization](https://github.com/mhigley/vscode-customization) and click on **mac.settings.json** or **win.settings.json** respectively, then select **raw** button to view the file.
* Save the file to your **Desktop**. Windows: `ctl` + `s` or Mac: `⌘` + `s`.

> Note: Windows users, your file will probably be saved as a .txt file. We'll fix that momentarily.

* Open your Terminal
* Windows:
  * `mv ~/Desktop/win.settings.json.txt ~/AppData/Roaming/Code/User/settings.json`
* Mac:
  * `mv ~/Desktop/mac.settings.json ~/Library/Application Support/Code/User/settings.json`

## Font
If you noticed in your `settings.json` file you just copied into the VSCode app, the very first line referred to a font you probably don't have on your system already. Let's fix that. 
Go to [https://github.com/tonsky/FiraCode](https://github.com/tonsky/FiraCode) and download a zipped version of the repo. 

![Screen Shot 2018-02-15 at 3.40.48 PM.png](resources/05B451819A961161D0480F57383B6A23.png =1440x900)

Unzip that file, double click into the `FiraCode-Master` folder then into the `distr` folder.

* Win:
  * Open the `ttf` folder and double click each file. Click the **install** button to add it to your system. 

![firacode.PNG](resources/71666CB9963E486BD0B49472DBF75524.png =758x388)

* Mac:
  * `⌘` + `space` and type `Font Book` and click on the result to open.
  * Open the `otf` folder and drag all the fonts into your **Font Book**.
  
![Screen Shot 2018-02-15 at 3.44.28 PM.png](resources/46BCB2E9EAD10AD37500175B0DFFBAD6.png =1440x900)