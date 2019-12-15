# Welcome to the lisaem-1.2.x wiki!

## News:

2019.12.15 I'm moving LisaEm to https://github.com/rayarachelian/lisaem please see the README.md

2019.09.29 This is a developer grade preview, you can expect tons of bugs and incomplete features, likely it will turn into a release in a month or two depending on free time, etc.

This is a bit of a rant here as I've not worked out all the details of all the moving pieces yet as well as to explain some of the decisions made, etc.

Note that the Widget code is incomplete, don't attempt to use this with a 2/10 88 ROM as it will fail to work. See the Changelog for descriptions of what has been worked on.

Some planned features may not make it into 1.2.7 but may be moved to 1.2.8.

The main driver for this release is the impending release of macosX Catalina which removes 32 bit support, thus forcing a 64 bit binary release of LisaEm

There are also weird issues based on which version of wxWidgets you use. If you use wxWidgets earlier than 3.12, such as 3.11 or so, you may see lots of menu issues now that I've switched some of the menu items to Radio Button rather than checkbox.

However, wx3.1.2 introduces a snag, at least in GTK on HiDPI ("retina" in Apple-speak) 4K+ displays. Instead of reporting the actual display resolution it returns 1920x1080p - not sure if this a GTK thing or a wxWidgets thing, however, wx3.1.1 does not behave this way. Ironically, I went into building 1.2.7 with the goal of addressing HiDPI issues as in 2017 my 2011 17" Macbook Pro died due to GPU failure, and due to concerns about repairability of the newer machines which feature glued in batteries, soldered in RAM, soldered in SSD, non-pro high priced laptops branded as pro, but limited in RAM and CPU, and other user-unfriendly anti-features, I decided to give up on Apple Inc. and go to Linux. In doing so I went to a 17" Acer Predator with a GTX1070 GPU and a wonderful 17" 4K display and 64G of RAM, on which LisaEm 1.2.6 and earlier look very tiny and unusable. So now with wx3.1.2 doing weird things with HiDPI mode, I've come full circle. :)

I highly recommend NOT using any wxWidgets that ships with your OS and instead compiling wx3.1.2 yourself, as they're going to be older and not as featureful.

I've not YET tested this code on macOS X and Windows, but will do so over the next few days and release a few binary releases, hopefully before Apple releases Catalina, though it may wind up being after. Once vetted through a few beta and release-candidate versions on win10 and macosx, the final 1.2.7 will be released in binary form as well.




2018.02.24 I've renamed this repo to lisaem-1.2.x.

The first LisaEm on github was the updated version of 1.2.6 for Raspbian.  The reason I versioned the repo 1.2.6 rather that simply naming it "lisaem" is because I still intend for the as of yet still unreleased 1.3 version with the new MMU and the separated libGen CPU to be the canonical repo named "lisaem".  This is because 1.3 has a completely different directory structure and a lot of rewritten CPU and MMU code, so it makes sense to separate them out and treat them as separate projects rather than the same beast.

However a few personal things happened to drive further development of the 1.2 versions.  Firstly my old early-2011 Macbook Pro 17" kicked the bucket with a BGA GPU failure.  I've since repaired it using a reflowing station, which is basically a glorified hair dryer with great heat control, but gave it to my wife.  I've decided to leave the Apple bandwagon for the greener pastures of Linux for many reasons including keyboards that are worse and worse with every new model, lack of ESC key (I'm a die hard vi guy), soldered in RAM, soldered in SSD, lack of ports, etc.

The machine I replaced it with has a 4K display, but LisaEm did not support HiDPI displays, and I wanted to use it, hence the upcoming 1.2.7 release will add HiDPI support.  This doesn't mean that the Lisa display or skin is 4K, but rather that it won't look tiny on a modern 4K or retina display.

There's a few hurdles to a release: drawing pixels with wxWidgets is ssslllowww and that resizing using the StretchBlit method looks terrible.



