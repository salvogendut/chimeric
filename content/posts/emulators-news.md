---
title: "Emulators news"
date: 2026-11-22T13:47:58+01:00
draft: false
---
On the software side I've been touching several different projects: Fixed a a few bugs in Geobench but I am meaning to dedicate a little more time to it as there's a few things that are still bothering me especially on the UI side. And last couple of weeks have been spent mostly in working on a couple of (Happy Years style ) emulators. The first one is called 'Prismatic' and uses, as a backend, the very good IRIS emulation engine developed by [ Techomancer](https://github.com/techomancer/iris/). Prismatic is essentially a GUI around IRIS and offers a number of useful features in a proved 1984-style interface. Could I not tackle SPARC emulation once MIPS had gone all the way in? Of course not, so [HELIOS](https://github.com/salvogendut/helios/) and [heliacal](https://github.com/salvogendut/heliacal/) were born. They aim to offer a similar experience if you want to emulate, say , a Sparcstation 20 with 2 CPUS a SX framebuffer , scsi disk, ethernet etc. Solaris works, NetBSD too but we are still in the early stage and performance is a bit poor. I wish other people helped on this

In parallel to this I have been working to 'Xiri' or , should I say, 'NetBSD-xiri' which is a custom NetBSD distro with some important kernel enhancements to make it run well on a SGI Indy (for now) and it sports the ability , hear me out, to run unmodified Irix binaries and even the entire 4DWm desktop!!! I am planning to hook up one of my real Octanes and see how far it goes.

Obviously, due to the well known NetBSD maintainers stance on AI-developed code, these improvements shall never find their way back into NetBSD and so XiriBSD is born (not yet but...it will be born soon as its own distro).


