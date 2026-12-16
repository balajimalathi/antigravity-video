---
name: react-three-rapier
description: >-
  Simulate 3D rigid-body physics in React Three Fiber using @react-three/rapier (pmndrs/react-three-rapier): Physics provider, RigidBody types, primitive/mesh colliders, InstancedRigidBodies, joints, sensors, collision callbacks, impulses/forces, and deterministic fixed-step simulation for rendered video. Use when adding physics or collisions to R3F scenes.
---

# React Three Rapier (`@react-three/rapier`)

WASM-backed 3D rigid-body physics for React Three Fiber. See `threejs-react-three-fiber` for R3F canvas and loop conventions.

## Installation

```bash
npm install @react-three/rapier
```

## Core Setup

Rapier loads its WASM binary asynchronously, so always wrap `<Physics>` inside `<Suspense>`:

```tsx
import { Suspense, useRef } from 'react';
import { Canvas } from '@react-three/fiber';
import { Physics, RigidBody, CuboidCollider, type RapierRigidBody } from '@react-three/rapier';

function FallingBox() {
  const bodyRef = useRef<RapierRigidBody>(null);
  return (
    <RigidBody
      ref={bodyRef}
      colliders="cuboid"
      restitution={0.4}
      friction={0.6}
      position={[0, 4, 0]}
      onCollisionEnter={({ other }) => {
        // React to impact
      }}
    >
      <mesh castShadow>
        <boxGeometry args={[1, 1, 1]} />
        <meshStandardMaterial color="#e07a5f" />
      </mesh>
    </RigidBody>
  );
}

export function PhysicsScene() {
  return (
    <Canvas shadows>
      <Suspense fallback={null}>
        <Physics gravity={[0, -9.81, 0]}>
          <FallingBox />
          <RigidBody type="fixed">
            <CuboidCollider args={[10, 0.5, 10]} position={[0, -0.5, 0]} />
          </RigidBody>
        </Physics>
      </Suspense>
    </Canvas>
  );
}
```

## Key Rules & Pitfalls

1. **Half-extents on explicit colliders:** Explicit Rapier colliders take **half-dimensions**, unlike Three.js geometries:
   - `<CuboidCollider args={[width / 2, height / 2, depth / 2]} />`
   - `<CylinderCollider args={[height / 2, radius]} />`
   - `<CapsuleCollider args={[halfHeight, radius]} />`
   - `<BallCollider args={[radius]} />`
2. **Do not mutate simulated mesh transforms directly:** For `dynamic` bodies, let Rapier own position/rotation. Drive bodies via `RapierRigidBody` ref methods:
   - `bodyRef.current?.applyImpulse({ x: 0, y: 5, z: 0 }, true)`
   - `bodyRef.current?.applyTorqueImpulse({ x: 0, y: 1, z: 0 }, true)`
   - `bodyRef.current?.setLinvel({ x: 2, y: 0, z: 0 }, true)`
   - For scripted/animated obstacles, use `type="kinematicPosition"` and call `setNextKinematicTranslation(...)` / `setNextKinematicRotation(...)` inside `useFrame`.
3. **Auto-colliders vs explicit:** `colliders="cuboid"` | `"ball"` | `"hull"` | `"trimesh"` (default `"cuboid"`). Avoid `"trimesh"` on dynamic bodies—use `"hull"`, compound primitive colliders (`colliders={false}` with child colliders), or keep `"trimesh"` strictly for `type="fixed"` level geometry.
4. **Sensors (triggers):** Add `sensor` on a `<RigidBody>` or collider and listen to `onIntersectionEnter` / `onIntersectionExit` for non-blocking trigger zones.
5. **Many bodies:** Use `<InstancedRigidBodies instances={...}>` with an `<instancedMesh>` child instead of dozens of individual `<RigidBody>` components.

## Deterministic Video Rendering

Never use `timeStep="vary"` when rendering frame-by-frame video. Pause the automatic loop and step Rapier manually per frame:

```tsx
import { useRapier } from '@react-three/rapier';

// Mount with <Physics paused timeStep={1 / 60}>
function ManualStepper() {
  const { step } = useRapier();
  // Call step(1 / 60) exactly once (or N substeps) per rendered video frame
  return null;
}
```
