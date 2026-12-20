# NES Story Machine

A 1 MB NES cartridge with two tiny neural networks inside. One makes up a story. The other one draws it, dot by dot, while the first one is still writing.

**[Play it in your browser](https://machinedidwhat.github.io/nes-story-machine/)** or [download the cartridge](story.nes) and open it in an NES emulator that supports MMC5 (FCEUmm, Mesen, FCEUX).

![The cartridge writing and drawing a story](preview.png)

Pick a hero with the arrows, press START. The moment you press it becomes the random seed, so the next story is a different one.

## What is inside

| | |
|---|---|
| Story network | 255,744 weights, 5 layers, 40 attention heads, a vocabulary of 228 word pieces |
| Picture network | 62,448 numbers, one hidden layer |
| CPU | the 8-bit one in the NES, 1.79 MHz |
| Memory | 2 KB in the console, 32 KB on the cartridge |
| Speed | 1.5 to 2.3 seconds per word piece, about 1.2 seconds per picture |
| A whole story | usually 8 to 16 minutes at real speed |

Nothing is streamed or looked up. There is no text of any story in the ROM, only the opening words. Every story starts with "Once upon a time, there was a", and the cartridge ships with the network's memory of those words already filled in. That is why it answers a few seconds after START.

## How the story network fits

It starts from [stories260K](https://huggingface.co/karpathy/tinyllamas/tree/main/stories260K) by Andrej Karpathy, a very small Llama-style model trained on TinyStories. I fine-tuned it with the cartridge's own arithmetic in the loop: every weight is one of eleven values (0, ±1, ±2, ±3, ±4, ±6), activations are whole numbers, and only the last 96 word pieces stay in memory. The vocabulary is cut down to the pieces these stories really use.

The 6502 cannot multiply, and it is slow at loops. So there are no weight tables. Every row of every matrix is compiled into a straight run of add instructions, one per weight, and the sums are kept in single bytes that wrap around at 255. That is why 912 KB of the cartridge is code that only adds. The attention part uses the multiplier that sits in the MMC5 chip on the cartridge.

The little faces in the corner are the 40 attention heads. A face lights up when its head has finished, and the words the heads looked at most turn blue.

## How the picture network draws

The cartridge listens to its own story. When a word it can draw is finished, the picture network gets 32 numbers for that word plus a bit of random noise, and answers with a 16×16 picture in six colors, two dots by two dots. The noise is why the same cat can come out a little different the next time.

It also keeps track of a few things:

- "a robot named Amy" means Amy is the robot from now on
- "a red ball" comes out red and stays red until the story ends
- when someone is mentioned again, they turn around

It knows 169 things to draw and 396 words for them.

## What it is not

It is a very small network, so the stories wander. People turn into other people, and a robot can look at a cat and say "Thank you, little dog!" That is the charm.

I checked it against a separate reference version of both networks, word for word and dot for dot, in a 6502 emulator I wrote for this, and then ran it in FCEUmm. I have not run it on a real console yet. If you have a flash cartridge that can do MMC5 with 1 MB of PRG ROM and 32 KB of RAM, I would love to see a photo.

It is also not the first language model on an NES: [elya-nes](https://github.com/Scottcjn/elya-nes) by Scott Boudreaux got there before me.

## Credits

- [llama2.c](https://github.com/karpathy/llama2.c) and stories260K by Andrej Karpathy, MIT
- [TinyStories](https://huggingface.co/datasets/roneneldan/TinyStories) by Ronen Eldan and Yuanzhi Li, CDLA-Sharing-1.0
- The picture network learned from [Twemoji](https://github.com/jdecked/twemoji) (CC-BY 4.0), [Noto Emoji](https://github.com/googlefonts/noto-emoji) (Apache 2.0) and a few drawings of my own, all redrawn at 16×16 in NES colors
- Font: [font8x8](https://github.com/dhepper/font8x8) by Daniel Hepper, public domain
- The web page runs [FCEUmm](https://github.com/libretro/libretro-fceumm) (GPL-2.0) through [Nostalgist.js](https://github.com/arianrhodsandlot/nostalgist) (MIT)

NES is a trademark of Nintendo. This is a hobby project and has nothing to do with them.
