# How it works

Notes on the parts of [Grawlix](../README.md) that took some thought.

## The path of a frame

```mermaid
flowchart LR
    camera[Camera] --> expose
    film[Opened film] --> expose
    still[Opened photo] --> expose
    expose[Expose<br/>12 samples per character] --> linger[Linger<br/>only for some effects]
    linger --> typeset[Typeset<br/>a grid of character numbers]
    expose --> typeset
    typeset --> print[Print]
    print --> screen[Screen]
    print --> encoder[Video encoder]
    print --> picture[Photo]
    typeset --> text[Plain text]
```

All of this happens on one thread that owns the OpenGL context. The interface never draws the picture and never waits for it. It hands over the current look, and the next frame uses it. That's why nothing has to stop when a control is moved during a recording.

**Expose** draws the source into a small texture, 3 × 4 pixels for every character, with the tone in the alpha channel. Effects that bend the picture, like ripples, happen here by moving the point that gets sampled.

Dull scenes would only ever use the middle of a character set, so tones are stretched first. A 32 × 32 copy of the frame is read back to find the darkest and brightest tones that matter. Reading from the graphics chip normally makes everything wait, so the copy goes into a buffer and is picked up a frame later. The levels then move towards the new values gradually.

## Choosing a character

When a set is loaded, each character is drawn once at a small size and measured: how much of its cell is inked, and how much ink falls in each of 12 zones, 3 across and 4 down. The zones reach a fifth into their neighbors, so a thin stroke on a border still counts. Letters keep their place on the line instead of being centered one by one. That way a comma has its ink at the bottom, a quote has it at the top, and both can follow an edge.

On screen, each cell of the picture has 12 samples in the same layout. The character with the lowest miss is used:

```math
\text{miss}(c) = \lambda\,(\bar{s} - k_c)^2 + \sum_{i=1}^{12} \Big( \gamma\,(s_i - \bar{s}) - (z_{c,i} - \bar{z}_c) \Big)^2
```

| Symbol | Meaning |
|---|---|
| $`s_i`$, $`\bar{s}`$ | the 12 samples of the picture, and their mean |
| $`z_{c,i}`$, $`\bar{z}_c`$ | the 12 zones of character $`c`$, and their mean |
| $`k_c`$ | how much of its cell character $`c`$ covers |
| $`\lambda = 40`$ | how much tone matters compared to shape |
| $`\gamma = 1.5`$ | exaggerates detail in the picture, so soft edges still pull towards a matching character |

The first part is about brightness, the second only about shape, because both means are taken out of it.

Checking every character for every cell is wasteful: at 480 characters per line and a 3:4 frame that's over 150,000 cells. The set is sorted by coverage, so the search starts where the tone fits and walks outwards in both directions. As soon as the brightness part alone is worse than the best miss so far, nothing further out can win and that direction stops.

![One eye of the cat being set, character by character](media/pick.webp)

## Keeping it still

Camera noise is enough to make two similar characters trade places many times a second, and the picture boils. So the character a cell already has gets a discount: its miss is multiplied by 0.72, and a newcomer has to beat that. A real change easily clears that bar, and noise usually doesn't. It can be switched off in the settings.

## Sets with holes in them

Plain ASCII runs from a blank to `@` in small steps. Chess pieces don't. When there's a wide gap between two neighbors in a set, flat areas turn into bands.

Those sets are allowed to thin the ink: a heavier character in a weaker color can stand in for a tone the set doesn't have, at a price in the miss. How much a set may thin depends on its widest gap, so ASCII doesn't do it at all.

Words are a different case. The letters have to stay in order or nobody can read them, so there's nothing to choose. The tone comes from the typeface instead, which has a weight axis. Each letter is prepared in eight weights, from thin to black, and the picture decides which one to use where.

<img alt="The word coffee over and over, thin in the dark parts and bold in the bright ones" src="media/coffee.webp" width="420">

## Printing at any size

The typeset result is tiny: one number per character, plus a color. Printing looks up each number in an atlas of characters drawn for the size that's needed, so a film has the same crisp edges as the screen even when the two have different resolutions. Only the very largest letters in a photo outgrow the atlas, which stops at 160 pixels a character.

Photos can be larger than the biggest texture a phone allows. They're printed and read back in strips of 512 rows, so only memory limits their size.

## Effects

Four of the eight only bend the position that gets sampled: ripple, melt, paper jam and fold. Trace compares each sample with its neighbors and keeps the outlines. The other three need a memory:

- **Echo** keeps whichever has more ink, now or a fading then.
- **Only motion** compares each frame with a slow average and draws the difference.
- **Time slip** keeps up to 40 frames. The top row shows now, the bottom row shows the oldest one, and the rows between run through the rest. The frames are kept in the 12-sample form, which is much smaller than the pictures. They may take 80 MB at most, so very small characters get a shorter slip.

## Recording

```mermaid
sequenceDiagram
    participant C as Camera
    participant P as Press thread
    participant V as Video encoder
    participant M as Microphone
    participant F as File
    C->>P: frame, with the time it was captured
    P->>P: typeset once
    P->>P: print to the screen
    P->>V: print again at film size, same time
    M->>M: encode, on the same clock
    V->>F: compressed frames
    M->>F: compressed sound
```

Sound and picture have to agree on what time it is, and phones don't make that easy. Some cameras stamp their frames with a clock that keeps counting while the phone sleeps, others with one that doesn't, and the difference can be days. Grawlix compares each stamp with both clocks, sees which one it belongs to and converts it. The microphone is read against that same clock. Pausing takes the length of the pause off both.

Text is hard on video compression. Ordinary footage is mostly soft areas, and a frame of small characters is all edges. So films get roughly twice the usual bitrate. If the encoder refuses a size, the next smaller one is tried until it agrees.

## Films shot elsewhere

An opened film goes through the same passes, one frame at a time, as fast as the encoder will take them. Nothing is dropped to keep up. Slow motion holds more frames than the result needs, so the ones in between are left out. Sound is copied as it is when the file format allows it and re-encoded when it doesn't.

HDR films (HLG and PQ) are brought down to ordinary light while they're being sampled. Most of the picture is left alone and only the highlights are rolled off.

## Finding the lenses

Android has no simple way to ask which lenses a phone has. Some phones present one camera that hides three. Others list each lens separately, and some do a bit of both. What they all report is a focal length $`f`$ and the size of the sensor, whose diagonal is $`d`$. That gives a full frame equivalent, which can be compared between lenses:

```math
f_{35} = f \cdot \frac{43.27\ \text{mm}}{d}
\qquad
\text{factor} = \frac{f_{35}}{f_{35,\text{main}}}
```

The factor is what the button shows. Two that land within 12% of each other are treated as one lens. A lens that works out at 4.6× gets a 5× button, since phones tend to stay on the main lens until the number on the box, and pressing it should bring in the real one instead of a crop. If nothing sits near 2×, the middle of the main sensor fills in.

This part has no camera in it, only numbers, so it's covered by unit tests with made-up phones.

## Staying cool

A camera, a graphics chip and a video encoder running together make heat. Every pass but the last works at the size of the character grid, which is far smaller than the camera's picture. When Android reports that the phone is getting seriously hot, the screen shows every other frame. A recording still gets all of them.
