# City Simulator in Rust

## Goal
City Simulator in Rust is a high-performance city simulation engine written for both native and WebAssembly targets.
It uses data-oriented design and Bevy ECS to simulate large cities with about 30,000 entities, including buildings, vehicles, transit, utilities, and nature.
It is the simulation core for a future city-builder game where players place infrastructure, manage budgets, and respond to disasters.
The design favors cache-friendly data, graph algorithms, and zero-copy buffers so dense cities stay fast.

## Existing Features
- Data-oriented simulation core built on `bevy_ecs`, `glam`, `petgraph`, `kurbo`, `bytemuck`, `rand`, `serde`, and `bincode`.
- `CitySimulator` world and schedule with a fixed update loop, global resources, and helper methods to spawn buildings and roads.
- Building types for residential, commercial, industrial, service, and utility use.
- Power and water network components, with power aggregation and distribution systems, supply and demand accounting, and network IDs.
- Grid and spatial indexing with grid positions, multi-cell footprints, a spatial hash, and flat city grid data.
- Road network with Bezier road splines, multi-lane geometry, connectivity, navigation weights, and repair orchestration.
- Native WASM bindings that expose simulator creation, update, time, and building spawning to JavaScript.
- Agents for cars, buses, trains, and emergency vehicles with routes, itineraries, multi-modal journey legs, path progress, bus stops, transit dispatch, and train signaling.
- Maintenance systems for infrastructure decay, passive and manual repair, construction sites, entity recycling with versions, and an event log.
- Disasters such as fires, tornadoes, and other events, with fire spread influenced by wind.
- Nature systems for vegetation growth and healing, soil decompression, and particles.
- Economy resources for city budget, maintenance funds, tax generation, and building abandonment.
- Rendering bridge with camera, overlay mode, global uniforms, dirty sectors, visual intensity, and brownout dimming data.

## Next Steps
- **Playable WebGPU client** — Build a small WebGPU or WebGL renderer and a demo page with camera controls, building placement, and speed controls. This turns the engine into something people can try in a browser and share.
- **Complete water and sewage simulation** — Add water aggregation, distribution, and priority rules to match the existing power system. Water components exist, but no water systems run yet, so this closes a core gameplay gap.
- **Distance-based brownouts and visible dimming** — Implement priority allocation when supply is lower than demand, then drive flicker and dimming from the load factor. Clear visual feedback makes utility planning intuitive for players.
- **Save, load, and share cities** — Use the existing `serde` and `bincode` dependencies to add save files, autosave, and URL seeds. Players can resume sessions and share cities, which helps word-of-mouth adoption.
- **Guided tutorial and scenario goals** — Add an intro city, milestones, and challenge scenarios such as a disaster recovery map. Clear goals help new players understand what to do in the first five minutes.
- **Traffic and demand depth** — Add residential, commercial, and industrial demand, land value, service coverage, and pollution. These systems create the trade-offs that make city builders engaging.
- **Stress tests and WASM benchmarks** — Add a 30,000-entity benchmark, memory checks, and CI performance budgets for native and WASM builds. Published numbers prove the performance promise and prevent regressions.
- **Data overlays and alerts** — Add overlays for power, water, traffic, fire risk, and land value, plus an event feed for disasters. Players can diagnose problems quickly instead of guessing.
- **Mod and content API** — Add data-driven building definitions, scenario files, and a short modding guide. Community-made maps and buildings extend replay value and attract contributors.
