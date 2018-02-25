# Welcome to the lisaem-1.2.x wiki!

## News:

2018.02.24 I've renamed this repo to lisaem-1.2.x.

The first LisaEm on github was the updated version of 1.2.6 for Raspbian.  The reason I versioned the repo 1.2.6 rather that simply naming it "lisaem" is because I still intend for the as of yet still unreleased 1.3 version with the new MMU and the separated libGen CPU to be the canonical repo named "lisaem".  This is because 1.3 has a completely different directory structure and a lot of rewritten CPU and MMU code, so it makes sense to separate them out and treat them as separate projects rather than the same beast.

However a few personal things happened to drive further development of the 1.2 versions.  Firstly my old early-2011 Macbook Pro 17" kicked the bucket with a BGA GPU failure.  I've since repaired it using a reflowing station, which is basically a glorified hair dryer with great heat control, but gave it to my wife.  I've decided to leave the Apple bandwagon for the greener pastures of Linux for many reasons including keyboards that are worse and worse with every new model, lack of ESC key (I'm a die hard vi guy), soldered in RAM, soldered in SSD, lack of ports, etc.

The machine I replaced it with has a 4K display, but LisaEm did not support HiDPI displays, and I wanted to use it, hence the upcoming 1.2.7 release will add HiDPI support.  This doesn't mean that the Lisa display or skin is 4K, but rather that it won't look tiny on a modern 4K or retina display.

There's a few hurdles to a release: drawing pixels with wxWidgets is ssslllowww and that resizing using the StretchBlit method looks terrible.



