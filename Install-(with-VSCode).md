## Install Exalt
Download the latest release here: https://github.com/thane98/exalt-rs/releases

Unzip the archive and put it wherever you normally put your hacking tools. Do *not* separate exalt-cli.exe from the std folder. Then open `decompile.bat` in a text editor and make the following changes:
* Change FE10 to the game you are targeting (ex. FE14).
* Change "exalt.cli" to the full path of the executable. Ex. If I put Exalt in "C:\MyTools\Exalt" I would change this to "C:\MyTools\Exalt\exalt.cli.exe". Note the quotes since this will probably break if your path is not quoted and includes spaces.

From there you can drag scripts over `decompile.bat` and it will decompile them to Exalt scripts (*.exl).

## Install the Exalt VSCode Plugin
* Install VSCode first: https://code.visualstudio.com/

* Download the latest plugin release from here: https://github.com/thane98/exalt-vscode/releases
    * You want the *.vsix file. The other files are source code.
* In VSCode, go to extensions.
* Open the "..." menu and select "Install from VSIX".
* Select the VSIX file you downloaded from the releases page.
* Done!

## Set Up a Compile Shortcut
This will make compiling an Exalt script your default build task in VSCode. This way you only need to press `Ctrl + Shift + B` to compile an open script. If you don't want this, there are lots of other ways to set up a shortcut to make compiling scripts easier. This StackOverflow post may be helpful: https://stackoverflow.com/questions/30057191/is-it-possible-to-assign-different-shortcuts-to-different-tasks-in-vs-code

Directions:
* In VSCode, press `Ctrl + Shift + P` and search for and select "Tasks: Open User Tasks". If you get a prompt, select whatever you want.
* Replace the file with something like this:
```
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Compile Exalt",
            "type": "shell",
            "command": "'Your\\Path\\To\\Exalt\\Here\\exalt-cli.exe' -g FE10 compile ${file}",
            "problemMatcher": [],
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```
* Change `Your\\Path\\To\\Exalt\\Here\\exalt-cli.exe` to the actual path where you put exalt-cli.exe and the std folder. Save.
* When you have an Exalt script open, you can press `Ctrl + Shift + B` to build. This will open a terminal and show no output if the file compiled successfully or a build error if there were problems.