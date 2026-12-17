# Ground Fog (Forge 1.20.1, client-side)

Re-creates Particle Rain's fog: flat fog layers + upright fog sheets spawned as particles on
dirt-type ground in wet/spooky biomes, and for a random while after rain stops.
All defaults match Particle Rain 4.0.0. Client-side only (works on servers without the mod).

## Build
- **GitHub:** upload this folder (including the hidden `.github` folder), open Actions,
  run "Build mod jar", download the `groundfog-jar` artifact.
- **Locally:** JDK 17, then `./gradlew build`; jar is in `build/libs/`.

## Config
`config/groundfog-client.toml` in your Minecraft instance (created on first launch).
If you have an old one from an earlier version, delete it so the new defaults apply.
