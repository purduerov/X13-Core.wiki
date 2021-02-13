# Quality of Life Ubuntu Improvements

## Fix Windows And Ubuntu Fighting Over The Hardware Clock
Basically Windows uses the hardware clock in local time while Ubuntu uses the hardware clock in UTC (universal time). The easiest way to fix this is to force Ubuntu to use local time. Simply open a terminal and type 'timedatectl set-local-rtc 1 --adjust-system-clock'. After running the command, check if Ubuntu is is now using local time with 'timedatectl'.

You can force Windows to use UTC instead, but you have to modify the registry. There's nothing stopping you and you can follow [these](https://ourcodeworld.com/articles/read/1063/how-to-fix-time-modification-on-your-computer-with-dual-boot-windows-10-and-ubuntu-18-04) instructions, but its a bit more work than one line of code.

## Make Grub Automatically Use Last Boot OS
When you initially setup grub, it will always by default to boot into Ubuntu. While Ubuntu _is_ so much better than Windows, it can get annoying. To instead boot into the previously loaded operating system, you can follow [these](https://ostechnix.com/configure-grub-2-boot-loader-settings-ubuntu-16-04/) instructions here. That article also explains how to do a bunch of fun other grub personalization as well if you're into that sort of thing.

## Use Proprietary Drivers
In Ubuntu there is the option of using proprietary drivers. Proprietary drivers allow you better performance, lower temps, and allow for additional features. [This](https://itsfoss.com/install-additional-drivers-ubuntu/) article describes how to allow this in much better detail than I would ever be able to. 
