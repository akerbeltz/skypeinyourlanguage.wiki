To update your local repo:
$ git pull

To create a .po from a .lang:
$ cd scripts
$ bash lang2po.sh ../lang/Farsi.lang > ../po/fa.po

To commit a file:
$ git add fa.po
$ git commit -m "adding Farsi po file"

To remove a file:
$ git rm Azərbaycanca.lang
$ git commit -m "Removed file"

(you may have to $ git push, depending on your settings or, on newer distros: $ git config --global push.default matching)

To create the English source template (.pot) put the new English.lang in the lang/ folder and:
$ make po/skype.pot

To convert a .po from Transifex back to .lang (put the .po into the ../po directory):
$ make po2lang

Before making the N'ko lang file, open the nqo.po and do a global replace of \\\ to \, Transifex inserts them for some reason.


To get a custom language file into Skype on Linux, do the following:
1) Localize the skype_en.ts file on Transifex
2) Export this file and rename it skype_00.ts
3) Making sure QT Linguist is installed, exectue **$ lrelease skype_00.ts** (this creates the .qt file which is also needed). To lrelease severy ts files at the same time use **$ ls *.ts | xargs lrelease**
4) Paste these into the folder with the Skype ts and qm files in it, usually: 
$ sudo cp -a ../path/skype_en.ts /usr/share/skype/lang/
$ sudo cp -a ../path/skype_en.qm /usr/share/skype/lang/

This provides a localized interface except for the login screen and the countries list. You select it under Options > Custom (skype_00)