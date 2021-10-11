# Issue on Windows CLI | CMD not showing up correct 

_thanks for this fix go to fangofan#2691 and Sushi+TMC#9835 for reporting and finding/posting  the solution !_

_join us on [join Discord](https://discord.gg/RbbTvPqZ55)_

Windows CLI does not showup  correct special chars like:

![error on cli special chars not correct](https://raw.githubusercontent.com/FandomGold/Guides/main/Images/specialchars_issue_img.png)

It's an issue with CMD reading ANSI as Unicode and not displaying colour info correctly. You can fix this by making a registry change, which will work in all Windows 10 versions later than build 16257 (released in August 2017): 

Open start menu and search for Registry Editor
Navigate to (and select the folder) "HKEY_CURRENT_USER\Console"
Ensure your view matches the picture!
Go to Edit > New >DWORD (32-bit) value
Name it "VirtualTerminalLevel"
Right click the entry you just made and enter the value: 00000001

![registry fix - edit - for cmd on windows ](https://raw.githubusercontent.com/FandomGold/Guides/main/Images/specialchars_issue_registryfix.png)

Next time you launch CMD it'll be fine!

![after fix applied ](https://raw.githubusercontent.com/FandomGold/Guides/main/Images/specialchars_issue_fixed.png)

_thanks for this fix go to fangofan#2691 and Sushi+TMC#9835 for reporting and finding/posting the solution !_

_join us on [join Discord](https://discord.gg/RbbTvPqZ55)_