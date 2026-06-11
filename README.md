# Ring Shader

A real-time 3D particle ring built with React, Three.js, and custom GLSL shaders. Five thousand instanced cone shards fly outward from a torus, animated entirely on the GPU using curl noise, per-particle lifecycle management, and a three-stop color gradient that shifts as each shard travels.

![Tech Stack](https://img.shields.io/badge/Three.js-black?style=flat&logo=threedotjs)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat&logo=typescript)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat&logo=vite)

---

## Features

- **Instanced rendering** — 5000+ particles in a single draw call via `InstancedBufferGeometry`
- **Custom GLSL shaders** — full vertex and fragment shader, no built-in Three.js materials
- **Curl noise** — divergence-free turbulence computed in the vertex shader, giving the ring a fluid, smoke-like motion
- **Lifecycle gradient** — each shard cycles through three colors (birth → peak → fade) as it moves outward
- **Dynamic shadows** — two dark spots orbit the ring, creating pulsing depth variation
- **Post-processing** — Bloom and Vignette via `@react-three/postprocessing`
- **Live debug GUI** — every parameter tweakable at runtime with Leva

---

## Tech Stack

| Layer | Library |
|---|---|
| 3D rendering | [Three.js](https://threejs.org) |
| React integration | [@react-three/fiber](https://docs.pmnd.rs/react-three-fiber) |
| Helpers & loaders | [@react-three/drei](https://github.com/pmndrs/drei) |
| Post-processing | [@react-three/postprocessing](https://github.com/pmndrs/react-postprocessing) |
| Debug GUI | [Leva](https://github.com/pmndrs/leva) |
| Build tool | [Vite](https://vitejs.dev) |
| Language | TypeScript |

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm 9+

### Install and run

```bash
git clone https://github.com/Adwaith-R-Nair/Ring-Shader.git
cd Ring-Shader/ring-react
npm install
npm run dev
```

Open `http://localhost:5173`. Use the panel in the top-right corner to tweak every parameter live.

### Build for production

```bash
npm run build
npm run preview
```

---

## Usage

Drop the `EnergyRing` component inside any React Three Fiber `Canvas`:

```tsx
import { Canvas } from '@react-three/fiber';
import { OrbitControls } from '@react-three/drei';
import { EffectComposer, Bloom } from '@react-three/postprocessing';
import { EnergyRing } from './components/EnergyRing';

export default function App() {
  return (
    <Canvas camera={{ position: [0, 0, 16], fov: 60 }}>
      <color attach="background" args={['#04000A']} />

      <EnergyRing
        particles={5000}
        ringRadius={3.474}
        color1="#FF006E"
        color2="#8338EC"
        color3="#3BF4FB"
        noiseStrength={0.12}
        rotationSpeed={0.2}
      />

      <OrbitControls enableDamping />

      <EffectComposer>
        <Bloom intensity={2.0} luminanceThreshold={0.02} radius={0.6} />
      </EffectComposer>
    </Canvas>
  );
}
```

---

## Component API

All props are optional. Defaults reflect the Synthwave Nebula preset.

### Geometry

| Prop | Type | Default | Description |
|---|---|---|---|
| `particles` | `number` | `5000` | Number of shard instances |
| `ringRadius` | `number` | `3.474` | Radius of the ring |
| `dispersalInner` | `number` | `0.0` | Inner tube thickness |
| `dispersalOuter` | `number` | `0.5` | Outer tube thickness |
| `directionSpread` | `number` | `0.15` | Random angular spread on each shard's outward direction |

### Visuals

| Prop | Type | Default | Description |
|---|---|---|---|
| `color1` | `string` | `#FF006E` | Birth color (particle spawn) |
| `color2` | `string` | `#8338EC` | Peak color (mid-lifecycle) |
| `color3` | `string` | `#3BF4FB` | Fade color (particle death) |
| `shardSize` | `number` | `0.65` | Global scale multiplier |
| `shardLength` | `number` | `0.8` | Cone length |
| `shardThickness` | `number` | `0.025` | Cone base radius |

### Animation & Physics

| Prop | Type | Default | Description |
|---|---|---|---|
| `outwardSpeed` | `number` | `1.0` | How fast the lifecycle clock ticks |
| `outwardDistance` | `number` | `1.68` | How far shards travel before resetting |
| `noiseStrength` | `number` | `0.12` | Curl noise displacement amount |
| `rotationSpeed` | `number` | `0.2` | Ring rotation speed |
| `lifeFadeIn` | `number` | `0.3` | Lifecycle fraction over which shards fade in |
| `lifeFadeOut` | `number` | `1.0` | Lifecycle fraction at which shards begin fading out |

### Shadows

| Prop | Type | Default | Description |
|---|---|---|---|
| `shadowRadius` | `number` | `4.5` | Radius of each orbiting dark spot |
| `shadowDarkness` | `number` | `1.0` | Intensity of the shadow dimming |
| `shadowSpeed` | `number` | `0.5` | How fast the shadow spots orbit |

### Fragmentation

| Prop | Type | Default | Description |
|---|---|---|---|
| `fragmentAmount` | `number` | `0.3` | How much noise breaks up the shard shape |
| `fragmentScale` | `number` | `5.0` | Spatial frequency of the fragmentation noise |
| `fragmentSpeed` | `number` | `0.2` | Animation speed of the fragmentation |

### GLB Model

| Prop | Type | Default | Description |
|---|---|---|---|
| `modelPath` | `string` | `/models/Triangle.glb` | Path to a `.glb` file (relative to `public/`) |
| `modelScale` | `number` | `1.0` | Model scale |
| `modelPosition` | `[x, y, z]` | `[0, -0.5, 0]` | Model position |
| `modelRotation` | `[x, y, z]` | `[0, 0, 0]` | Model rotation in radians |
| `modelColor` | `string` | `#ffffff` | Tint applied to the model's materials |

---

## How It Works

### GPU-side particle animation

No particle positions are updated on the CPU each frame. Every shard's position is a pure function of time, computed in the vertex shader:

```glsl
float life = mod(uTime * uOutwardSpeed + aLifeOffset, 1.0);
vec3 pos = aInstancePosition + aDirection * (life * uOutwardDistance);
```

`aLifeOffset` is a random value baked into each shard at startup. It staggers the particles so they don't all reset at the same moment. The result: a continuous stream with no per-frame CPU involvement.

### Curl noise

Regular noise produces jitter. Curl noise computes the mathematical curl of a 3D simplex noise field, producing a divergence-free vector field — particles flow around each other like smoke rather than scattering randomly:

```glsl
vec3 displacement = curlNoise(pos * 0.5 - vec3(0.0, 0.0, uTime * 0.2));
pos += displacement * uNoiseStrength;
```

### Lifecycle color gradient

The fragment shader maps each shard's lifecycle value (0→1) through three color stops:

```glsl
float half1 = clamp(vLife * 2.0, 0.0, 1.0);
float half2 = clamp((vLife - 0.5) * 2.0, 0.0, 1.0);
vec3 color = mix(mix(uColor1, uColor2, half1), uColor3, half2);
```

### Shard orientation

Each cone rotates to point along its outward direction using Rodrigues' rotation formula built into a `mat3` in the vertex shader. The orientation also blends with the local curl vector, so shards tilt naturally with the flow.

### Additive blending

The shader material uses `THREE.AdditiveBlending`. Where particles overlap, their colors add together — dense regions become naturally bright and trigger the Bloom post-processing effect.

---

## Project Structure

```
ring-shader/
├── index.html                   # Vanilla HTML prototype
├── .gitignore
└── ring-react/                  # Main React application
    ├── public/
    │   └── models/
    │       ├── Triangle.glb
    │       └── Triangle-transformed.glb
    └── src/
        ├── components/
        │   ├── EnergyRing.tsx   # Core component + GLSL shaders
        │   └── Triangle.tsx     # GLB model loader
        ├── App.tsx              # Demo app with Leva controls
        ├── AppWithModel.tsx     # Minimal example with custom GLB
        ├── StandaloneExample.tsx
        └── main.tsx
```

---

## License

MIT
