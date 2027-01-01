# A tribute to Explicit
2026-12-31

![opening scene](uploads/demo96_opening.png)

This year marks 30 years since 1996, maybe the best year of the PC demoscene. It was just between 1993,
when demos were merely a sequence of video effects [1] in random order with cool music
(Xography Elements, Triton Crystal Dream 2), and 1997, when they became overproduced, overengineered,
high-impact videos stuffed with effects to the limit (Pulse Square, Acme 303). And I am not even talking about
the insane hardware 3D demos of the millennium (Farbrausch fr-08: .the .product) that changed demos forever [2].

Somewhere between these two milestones, the demoscene experienced a hype with multiple events popping up all around.
Mostly in Europe, in Finland and nearby countries. And what about Canada?

I wouldn't be wrong in saying that the best event in the US and Canada was NAID'96, the first and the greatest.
Sadly, I couldn't visit it in person, but watched all the demos and videos from the event that I could find.
This was the party of all time.

Hornet's Explicit [3] was clearly the winner. Catchy tune, inspiring messages, a reference to the Amiga Boing meme,
and a total banger of a rave dance. The history part was cool, maybe the best, even though it wasn't
historically correct. This demo became my fav, I watched it over and over and couldn't get enough.

Somehow, the idea of recreating the demo slowly started possessing me. It is definitely a coding masterpiece,
and recreating the works of the masters is part of learning the craft. And I was also super curious whether Java
could be used for this [4]. Demos are demanding in everything - graphics, sound, perfect timing. I wanted to try.

![fish are happy](uploads/demo96_fish.png)

And I didn't have any idea what to do, but I knew I needed a dot, so we put a dot on the BufferedImage,
which then was painted to the Swing JFrame. It became a bitmap library, already evolved through three versions
as of today. Sound was essential too, and it was a great luck that the Java runtime has a powerful
audio synthesizer, Gervill, that could handle all the real-time mixing during S3M playback.
And the 3D code was also an exciting journey of exploring the amazing JavaFX and repeating all its logic
in software to add some features that were not available by default.

The end of the year is when I usually have a time for happy coding [5]. I looked at my projects and
found out that all the pieces were done and it was possible to assemble them together.
All the scenes seemed possible to recreate.

Except for one small thing. The movements of the objects. They were always a little off in my code.
The vectors had to be captured from the real demo to look right, and extracting them was another delightful
software challenge described in [the previous post](DemoDisassembly.md).

And now it is the last day of the year, and [the demo is done](https://github.com/alekseibalan/explicit).

It is still unbelievable that everything was possible to make with Java and JavaFX.
So it turned out to be not only an appreciation of the demo, but also of Java. Everything was made using its runtime.
3D made with JavaFX [6], 2D with AWT, music with Gervill.

![warp scene](uploads/demo96_warp.png)

Some trivia for you to enjoy:

The cube is broken! Imagine being the one who tries to use the objects and starts with the simplest one - the cube,
only to fail to understand why everything is wrong. I felt totally trolled.

Besides the compo version 0.97, there exists a release version 1.02. It contains a Hornet 3D logo, one more music file
and a hidden manga part. I don't know how to activate this easter egg. Do you know? Please leave a comment below.

There are no square brackets in the font, and the instruction `Mov ch,ss:bx` looks strange. Something that
was noticed a long time ago finally got an explanation.

Scenes were rendered in true color and postprocessed with 2D effects (blur, fade). To fit the colors into the 256 limit,
each scene had two main colors (black/darkred/brightred in the warp scene, darkpurple/brightpurple in the logo)
and a table converting true color to indexed. [7]

In the bouncing scene, the light source is rapidly moving inside a small area. It is difficult to see,
but it gives the scene this warm candlelight feeling, almost subconscious.

```
As I sit here, I can't help but think of all the productions the PC scene has
released over the years.  Thousands upon thousands of files are on our
archive, each one the result of dedicated effort.  With all of those files,
how does Explicit really fit into the big picture?  Three years down the
road, who will still remember it?

- Snowman / Hornet, EXPLICIT.NFO
```

Someone will. The scene remembers.

Thanks for reading.

[1] and the obligatory vertex/poly counter

[2] triggering a backlash "demoscene is dead"

[3] Hornet are the ones who made Mindcandy, hosted ftp.cdrom.com with demos and did many things for the scene

[4] it can, and Java demos were an official category at some parties

[5] happy coding - the process of coding without limits; no goals, no deadlines or best practices

[6] JavaFX doesn't include deprecated technologies like Gouraud shading or pixel vectors,
and these were computed by a software renderer. Sadly, it doesn't include environment mapping either

[7] the full true-color VESA demos were just a few years away
