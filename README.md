# Grawlix

A camera for Android that types what it sees.

![Four scenes filmed with Grawlix: a cat, a sunset, a coffee and a record, each changing characters and colors](docs/media/hero.webp)

*Grawlix: the @#%&! that comic characters swear with.*

Point it at something and the viewfinder fills with characters, picked to follow the shapes in the picture. Take photos up to 48 MP, or film with sound in up to 4K if the phone can. Everything happens on the phone. The app doesn't even ask for internet access.

Still in the works, and not on Google Play yet.

![The app in four looks: blueprint, newsprint, directory yellow and riso](docs/media/phones.webp)

The buttons are printed in the same two inks as the picture, so the whole app changes with it. If a color would make them unreadable, they shift shade until they aren't.

## Change it while it's rolling

![Left: a phone recording a cat while size, color, characters and effect change. Right: the film it saved.](docs/media/recording.webp)

The phone on the left, the film it saved on the right. Every control keeps working during a recording, and the changes end up in the film.

There's also a [30 second film](https://github.com/yam333/Grawlix/raw/main/docs/media/promo.mp4) with sound (MP4, 4 MB).

## What it does

| Part | What you can do |
|---|---|
| Characters | 15 sets, from plain ASCII to braille, kana and chess pieces, or type in your own characters or words |
| Size | 16 to 480 characters per line |
| Color | 12 inks, one of them the real colors of the scene, or any two colors of your own |
| Effects | Ripples where you tap, time slip, melt, paper jam and four more |
| Lenses | Every one the phone offers, with zoom across them |
| Your own files | Open a photo or video that's already on the phone and print that |
| Second thoughts | Undo, redo, saved looks, and changing the look of a photo after it's taken |
| Taking it with you | Copy a photo as text, or save a video of it being typed |

Hold any button to see its name.

## How a character gets picked

The usual way is to sort characters from light to heavy and swap each brightness for one of them. That's the left side. Grawlix also looks at where the ink sits, so an edge gets a character that leans the same way.

![The same cat twice. Picked by brightness alone, the edges are noisy. Picked by shape as well, the eyes, stripes and paws are cleaner.](docs/media/shape.webp)

Each character on screen covers twelve small samples of the picture. Every character in the set was measured the same way once, when the set was loaded. The closest one wins.

![One eye of the cat being set, character by character, with the five closest candidates for each](docs/media/pick.webp)

## How a frame gets through

![One frame in four stages: camera picture, twelve-sample grid, character numbers, printed characters](docs/media/passes.webp)

Three passes on the graphics chip for every frame, and a fourth for effects that need a memory. What comes out of typesetting is a small grid of character numbers. Everything is printed from a grid like that at its own size, whether it's the screen, a film or a 48 MP photo, so the characters stay sharp in all of them.

[How it works](docs/how-it-works.md) has the rest: the matching formula, keeping characters from flickering, sound and picture on one clock, and finding out which lenses a phone really has.

## Built with

| Tool | What for |
|---|---|
| Kotlin 2.3, Jetpack Compose | The app and its interface. Compose Foundation only, no Material, with icons drawn on a pixel grid |
| OpenGL ES 3.0 | All the picture work, on a thread of its own |
| CameraX 1.7 | Camera, zoom and focus, with Camera2 underneath for telling lenses apart |
| MediaCodec, MediaMuxer | Recording, and printing films that were shot elsewhere |
| Media3 ExoPlayer | Playing those films while you choose a look |
| Python | Sounds, music and cutting the promo film |
| Blender | The cat and the other scenes |

About 9,800 lines of Kotlin, a 4.7 MB install, Android 10 and up.

## Where it stands

This is version 1.3. The source is private and the app isn't in a store yet, so there's nothing to download here for now.

The cat, the coffee, the record and the sunset are 3D scenes played to the app in place of a camera. Everything typed on top of them is the app's own output, apart from the three pictures under the "How" headings, which were redrawn from the same font and formulas.

## Coffee

If you like where this is going:

<a href="https://buymeacoffee.com/yam333"><img alt="Buy me a coffee" src="docs/media/coffee.webp" width="320"></a>

## License

There isn't one. The app, its name and everything in this repository are © 2026 [yam333](https://github.com/yam333), all rights reserved. See [LICENSE](LICENSE).

The typeface is [Martian Mono](https://github.com/evilmartians/mono) by Evil Martians, under the SIL Open Font License.
