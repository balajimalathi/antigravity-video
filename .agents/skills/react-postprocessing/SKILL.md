---
name: react-postprocessing
description: >-
  Add declarative WebGL post-processing effects in React Three Fiber using @react-three/postprocessing (pmndrs/react-postprocessing): EffectComposer, selective HDR Bloom, ToneMapping, DepthOfField, N8AO/SSAO, ChromaticAberration, Vignette, Noise, SMAA, Outline/Selection, and custom postprocessing Effect subclasses. Use when building or debugging R3F post-processing pipelines. For vanilla Three.js EffectComposer, see threejs-postprocessing.
---

# React Postprocessing (`@react-three/postprocessing`)

Declarative `pmndrs/postprocessing` wrapper for React Three Fiber (`@react-three/fiber`). For vanilla Three.js `EffectComposer`, use `threejs-postprocessing`; for general R3F scene setup, see `threejs-react-three-fiber`.

## Installation

```bash
npm install @react-three/postprocessing postprocessing
```

## Core Setup & Selective HDR Bloom

Always wrap passes inside `<EffectComposer>`. For clean selective bloom, keep `luminanceThreshold={1}` with `mipmapBlur`, set `toneMapped={false}` on glowing materials, and push their color or `emissiveIntensity` above `1.0`:

```tsx
import { Canvas } from '@react-three/fiber';
import { EffectComposer, Bloom, ToneMapping, Vignette } from '@react-three/postprocessing';
import { ToneMappingMode } from 'postprocessing';

export function Scene() {
  return (
    <Canvas gl={{ antialias: false }}>
      <mesh>
        <sphereGeometry args={[0.6, 32, 32]} />
        <meshStandardMaterial
          color="#ffaa33"
          emissive="#ffaa33"
          emissiveIntensity={2.5}
          toneMapped={false}
        />
      </mesh>

      <EffectComposer multisampling={4}>
        <Bloom mipmapBlur luminanceThreshold={1} intensity={0.8} />
        <Vignette eskil={false} offset={0.2} darkness={0.6} />
        <ToneMapping mode={ToneMappingMode.ACES_FILMIC} />
      </EffectComposer>
    </Canvas>
  );
}
```

## Key Rules & Pitfalls

1. **Tone mapping order:** When using `<EffectComposer>`, let `<ToneMapping mode={ToneMappingMode.ACES_FILMIC} />` run as the final pass instead of double tone-mapping on individual materials. Use `toneMapped={false}` on HDR emitters.
2. **Antialiasing:** `EffectComposer` uses WebGL2 MSAA via `multisampling={4}` (set `0` when using `<SMAA />` or when headless Chromium needs lower VRAM/cost). Set `gl={{ antialias: false }}` on `<Canvas>` to avoid redundant default framebuffer MSAA.
3. **Selective Outline (`Selection` / `Select`):**
   ```tsx
   import { Selection, Select, EffectComposer, Outline } from '@react-three/postprocessing';

   <Selection>
     <EffectComposer autoClear={false} multisampling={4}>
       <Outline blur edgeStrength={4} visibleEdgeColor={0xffffff} />
     </EffectComposer>
     <Select enabled>
       <mesh />
     </Select>
   </Selection>
   ```
4. **No invalid children inside `<EffectComposer>`:** Do not return `false`/`null` carelessly from complex expressions if older versions expect valid effect elements; either mount conditional effects cleanly or drive `intensity`/`opacity` to `0`.
5. **Custom `Effect`:** Subclass `Effect` from `postprocessing`, wrap with `wrapEffect` (or `forwardRef` returning `<primitive object={effect} />`), and update uniforms in `useFrame` without recreating the effect instance each frame.
6. **Deterministic video capture:**
   - Avoid `<Noise>` with unseeded per-frame randomness if you need deterministic frame-by-frame renders.
   - If capturing canvas frames via `toDataURL()`, pass `gl={{ preserveDrawingBuffer: true, antialias: false }}` on `<Canvas>`.
