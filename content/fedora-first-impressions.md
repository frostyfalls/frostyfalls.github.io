---
title: First impressions of Fedora
lastmod: 2026-12-12 22:59:40
---

## Introduction

I've been on Void Linux for the past several years, without wandering eyes.
However, recently, I've been looking to get more out of my system, and have
felt restrained by what Void has to offer. I'll write about Void specifically
at a later date, but this is about what I've been experimenting with in the
meantime.

## Positives

Fedora is part of a family of distributions I've never used before. So, why?
I'll list what I can concretely see being better so far:

* Company backing
* A real supervision suite: systemd
* First-class Podman testing
* Software testing: Ansible, libvirt

Many might disagree on a company backed project, however this gives me more
trust in the distribution. Coming from Void, which was ran just by a handful of
volunteers, Fedora has some real meat on its bones when it comes to subprojects
and testing.

systemd? Really? Yes, really. It's refreshing using a supervision suite with
upstream support from all relevant software. This includes other projects such
as Podman, which creates the unit files from Quadlets. It's even relevant at a
user level: technologies such as D-Bus and PipeWire can be socket activated,
logind works out of the box -- meaning I can have a functional graphical
environment without hacks, certain background services that wouldn't be
supervised otherwise -- such as xdg-desktop-portal -- can be managed much
easier than just a simple forked process, and the list goes on.

Why did I mention Podman separately? Well, OCI containers, oh how I've missed
you. For the longest time, I detested them after using the technology for just
a brief period. Coming back to it? Well, with Podman Quadlets, it makes it
fantastic to work with software in a contained image. This mainly applies to
a server environment, but even on a desktop, it's great for using software that
isn't worth packaging for the host operating system.

Ansible and libvirt do work outside of Fedora, quite well in fact. However,
knowing that the software I use, including those two, are tested upstream on
the distribution I am running is nice assurance. I will say that using libvirt
on a non-systemd distribution is quite painful though; since Polkit isn't
necessary, there's mixed advice out there on securing libvirt.

## Negatives

Nearly everything is positive, but I'd like to note what speed bumps I
experienced when testing out Fedora:

* Separation between packaging format and package manager
* Certain corporate locked documentation
* More complicated tooling for custom image building

In essence: Void's repository tooling is very accessible, and XBPS is still my
favorite package manager. Why is there a separation of the format (rpm), along
with other command-line tooling (dnf, yum)? I'm aware that rpm is quite mature,
and I'm also aware that I'll eventually get around to learning it and its
tooling, but it was puzzling to me.

Corporate backing has many positives, but when it gets to the point of making
money from corporate contracts for documentation access, I lose some of my
eagerness. It's not very common I need something from one of the locked pages,
but it did come up a few times, which was annoying. There's still a big
community around Fedora/RHEL distributions, with many smart folk!

Void's tooling for creating custom images (mklive.sh), while very barbaric, did
work without much prior knowledge from the end user. I did some initial reading
into custom Fedora image creation, and it's very well supported; however, the
tooling does seem more complicated than Void's. It likely won't be as necessary
as it was on Void, since they release images more often, and in more variants!

## Conclusion

So, what's next? Using it on my primary desktop is next. How soon is that?
Quite, considering the positive experience I've had so far. Most of my testing
has been done in a server context, since I've moved my personal home server to
Fedora. I did some initial testing on a laptop as well, just to get some
familiarity with the stack in a GUI context on a systemd environment again.
