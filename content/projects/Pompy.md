+++
date = '2026-04-21T20:42:49+05:30'
draft = false
title = 'Pompy'
+++

## How it came about
I spend most of my time with my computer inside the terminal. Due to this, I am always on the search for applications that can do tasks within the terminal itself and without me having to open up some bloated frontend or GUI.

At the same time, I’ve had this somewhat persistent habit of trying to optimize how I work—tweaking my setup, refining workflows, and experimenting with different ways to stay focused.

One thing I kept coming back to was the Pomodoro technique.

I’d try it for a while, drop it, come back to it again. Not because it didn’t work, but because the tools I used around it never really fit into my workflow.

Every time I tried using Pomodoro timers before:
 - I had to switch out of the terminal
 - Open a browser or app
 - Interrupt whatever I was doing before

It seems like a minor inconvenience and like I'm complaining about nothing but for someone with a severe case of digital OCD like myself these things add up.

I wanted something that would start instatly, feel minimal and lightweight and live where I already work. 

At it's core, Pompy is very simple, and does some very basic things:
 - Configurable work sessions
 - Automatic short and long breaks
 - Multi-cycle support (with long breaks at intervals)
 - Clear tracking of work and break phases

But what I like about it is the novelty of it, of just installing it, running it and doing whatever you were doing before, and getting rid of it when you don't need it anymore.

## Making it real
For the longest time, Pompy was just a script sitting somewhere in my system. Something I’d run occasionally, tweak a bit, forget about, and come back to later.It worked—but it didn’t feel like a real project. At some point, I decided to take it a bit more seriously and actually ship it properly.

That meant:
 - Packaging it cleanly
 - Publishing it to PyPI
 - Putting it up on GitHub
 - Making sure someone else could install and use it without needing any context

That process ended up being more interesting than I expected.

There's a noticeable shift that happens when something goes from "a script I use" to "a tool someone else can install". You start thinking differently. Things that didn't matter before suddenly do:
 - Does it install properly on a clean system?
 - Does the CLI feel intuitive?
 - What happens if something breaks?

I had to clean up a lot of small things, like fixing packaging issues, dealing with naming conflicts (which is how it ended up published as `pompy-timer`, because `pompy` was already taken in PyPI) and setting up a  proper release workflow. It forced me to move beyond "It works on my machine."

I also delved into things I had never done before, like setting up automated tests, github workflows and CI checks. This was my first time setting up something like this end-to-end, and it gave me a better understanding of how projects are actually maintained and shipped.

## Final thoughts
Pompy started as a small attempt to fix a tiny annoyance in my workflow, but turning it into something installable and shareable made it much more than that.
It’s still a simple tool, but now it’s a real one.

Check it out on [github](https://github.com/Pseudozoid/pompy).
<br>or try it out on your system with `pipx install pompy-timer`.
