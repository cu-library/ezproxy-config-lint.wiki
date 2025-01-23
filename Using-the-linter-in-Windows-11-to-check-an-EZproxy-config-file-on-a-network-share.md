Here's a step-by-step example of using `ezproxy-config-lint` to lint an EZproxy config file on a network share, on a computer running Windows 11:

I'm running Windows 11 on my work computer. I visit https://github.com/cu-library/ezproxy-config-lint/releases, and download the file '[ezproxy-config-lint_Windows_x86_64.zip](https://github.com/cu-library/ezproxy-config-lint/releases/latest/download/ezproxy-config-lint_Windows_x86_64.zip)'. That gets downloaded to my Downloads folder.

Opening my Downloads folder, I right-click on 'ezproxy-config-lint_Windows_x86_64.zip' and select 'Extract all'. That creates a new folder called 'ezproxy-config-lint_Windows_x86_64'.

I then navigate to that new folder, and I see it contains a folder called 'ezproxy-config-lint_Windows_x86_64'. I right click on that inner folder and select 'Copy as path'.

I then open up a CMD terminal. To do that, click the Windows Start button, and type CMD. An option called 'Command Prompt' should come up. I click on that.

In the command prompt, I type `cd`, then hit the space bar, then right click. I then press Enter. I type `dir` and press enter again. I see a file listing, which has a file listing which includes 'ezproxy-config-lint.exe'.

I now type `ezpro` and press tab. The rest of the executable's file name should get filled in automatically. Then I hit the spacebar, and type `-h`. Then I press enter. The help documentation for the linter should be printed to the screen.

My config file is on a network drive. In an explorer window, I navigate to the EZproxy config file, right click, and select 'Copy as path'. 

Then, I return to the command prompt. I type `ezpro`, press tab, hit the spacebar, then right click. The file path to the config file gets pasted as an argument to 'ezproxy-config-lint.exe'. I press enter, and the tool lints the config file. To stop processing, I can hold down the Ctrl button, and then press c. This is the same shortcut usually used for copying text, `CTRL+c`.