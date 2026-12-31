<div align="center">

<a href="https://hyperreal-rome.luca-tam04.workers.dev"><img src="docs/day.webp" width="840" alt="A scooter rides across Rome from dawn to night, with a tabby cat looking out of the rider's backpack. It ends in front of the lit Colosseum." /></a>

# Hyperreal Rome

**One day across Rome on a scooter, with a cat in the backpack.**<br />
It's a 3D world that runs live in your browser. Nothing here is a video.

### [▶ Ride it](https://hyperreal-rome.luca-tam04.workers.dev)

[Text version](https://hyperreal-rome.luca-tam04.workers.dev/#text) · [My actual portfolio](https://github.com/LucaTamSapienza/tiny-rome) · [Luca Tam](https://www.linkedin.com/in/luca-tam)

</div>

## The experiment

How close to a photograph can a coding agent get, alone, inside a web page?

On Christmas Eve 2026 I gave Claude Opus 5.6 a long brief about my life in Rome, one prompt, my copy of Blender and as many tokens as it wanted. It planned the work, modelled the streets, baked the light, played the result, looked at its own pictures and started again. 44 hours and about 790 commits later, the city was finished.

In between it got one bug report and a request to wrap up. My real portfolio is [Tiny Rome](https://github.com/LucaTamSapienza/tiny-rome), the same idea made to look like a toy. This one stays here to show how far an agent got on its own.

## One day, five places

You start in the saddle at dawn. If you touch nothing, the scooter rides by itself. Between one place and the next there's a tunnel, and its signs don't count kilometres: they count my age, from 12 to 22.

<table>
  <tr>
    <td width="50%"><img src="docs/dawn.jpg" alt="The scooter on a suburban road at dawn, with an ancient aqueduct behind." /><br /><b>Dawn, the edge of the city.</b> Finish building my first gaming PC in the garage. The zebra crossing is a piano, and the cat plays it.</td>
    <td width="50%"><img src="docs/san-lorenzo.jpg" alt="A square in San Lorenzo under a giant mural of a tabby cat." /><br /><b>Afternoon, San Lorenzo.</b> A hundred metres of wall paints itself while you ride along. Then the storm comes.</td>
  </tr>
  <tr>
    <td><img src="docs/martes.jpg" alt="A tree-lined avenue at sunset with parked cars and balconies." /><br /><b>Sunset, the office.</b> Go up to Martes AI and shoot at the hoop.</td>
    <td><img src="docs/minerva.jpg" alt="A colossal marble head of Minerva in a basin, at the blue hour." /><br /><b>Dusk, Minerva.</b> Ask her about me. A book comes down from the sky with the answer and its source. No source, no answer.</td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/colosseum.jpg" alt="Night at the Colosseum. The rider sits on a wall with two cats, and the arches read LVCA TAM FECIT." /><br /><b>Night, the Colosseum.</b> Ride around it. Eight arches light up, one for each thing I made or helped make.</td>
  </tr>
</table>

| | Ride | Get off, interact | Skip to my work |
|---|---|---|---|
| **Keyboard** | WASD or arrows | E | C |
| **Phone** | Hold, slide to steer | Tap | The button at the top right |

## Does it pass for a photo?

No. In the last of ten rounds the critics, which were agents too, put the frames of each place next to real photographs. They gave the five places between 6.8 and 7.1 out of 10. What gives it away:

- wheels and feet don't press on the ground;
- wet cobblestones shine the wrong way;
- my own body is the least believable thing in it;
- at dusk, floor, trees and people each catch a different light.

The marble face and the Colosseum came closest.

## How it's built

```mermaid
flowchart LR
  subgraph Make["Made on a Mac"]
    B["Blender, driven by Python<br/>models, rigs, baked light"] --> K["tools/assets<br/>meshopt, KTX2, WebP, Zstandard"]
    M["tools/mural, tools/sound<br/>paint and audio"] --> K
    L["world/layouts<br/>one JSON per place"]
  end
  subgraph Page["Runs in the browser"]
    J["world<br/>places, tunnels, weather, light"] --> S["core/stage<br/>WebGPU, or WebGL 2"]
    A["actors<br/>scooter, Luca, Lulù, camera"] --> S
    P["play<br/>one thing to do in each place"] --> S
    S --> F["Finished frame"]
  end
  K --> J
  L --> J
  F --> E["tools/eyes<br/>plays alone, takes pictures, measures"]
  E --> C["Critics"]
  C -. "fix the three worst things" .-> B
```

| Layer | What's there |
|---|---|
| **3D** | Three.js r188 with `WebGPURenderer`. Every shader is written once in TSL, and WebGL 2 is the fallback of the same code. |
| **Light** | Bounced light is baked in Blender Cycles. By day the sun is live, with its own shadows. Night is baked whole. |
| **A frame** | The scene, a sharper picture rebuilt from the previous frames, glow, and one last pass for everything else. |
| **Quality** | Four levels, picked by the page and corrected while you ride. |
| **Streaming** | The next place loads while you're in the tunnel, and the tunnel grows until it's ready. There's no loading screen. |
| **Code** | About 48,000 lines of TypeScript for the site, 70,000 of Python for models, paint and sound. Vite, no framework, no server. |
| **Hosting** | Static files on Cloudflare Workers. |

| Measured on a MacBook with an M2 Pro | Computer | Phone version |
|---|---|---|
| Download before the first metre | 14.5 MB | 8.6 MB |
| First metre | 3.7 s | 2.4 s |
| Whole day in Safari, average | 57.6 fps | 57.6 fps |

The phone version was measured on the Mac, not on a real phone.

### The part that made it work

The agent couldn't trust its own opinion of its own work, so it built itself a pair of eyes. `tools/eyes` opens the game in real Chrome, rides it, takes pictures at fixed distances, films and measures. Each round the pictures went to a critic with no knowledge of the code. The three worst things got fixed, and the round started again.

The rules it followed are in [AGENTS.md](AGENTS.md), written for an agent. The first paragraph is not modest.

## Run it

```sh
npm install
npm run dev      # http://localhost:5180
npm run build    # static site in dist/
npm test
npm run eyes     # plays the game alone in Chrome, takes pictures, measures
```

The finished assets are in the repository, so it's a big clone: about 180 MB. You don't need Blender unless you want to rebuild them.

## Credits

Models, textures and sounds made by others are listed one by one in [CREDITS.md](CREDITS.md), with author and licence. Thanks to everyone who shares scans of Rome, cats and small old cars.
