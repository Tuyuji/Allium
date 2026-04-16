# Leek

Leek is the Wayland compositor for the Allium desktop environment, 
built on [Trinove](https://github.com/Tuyuji/Trinove).

## Building

### Requirements

You'll need at least a Vulkan 1.1 or greater GPU for GPU-accelerated Wayland clients,
otherwise Dawn will most likely fall back to software rendering.

Package requirements:
- SDL3
- python3 (build time)
- xkbcommon
- libwayland-server
- Dawn

You'll need to build or download dawn at commit hash `4ac004b` / [v20260403.135149 ](https://github.com/google/dawn/releases/tag/v20260403.135149)
and put the static library in Trinove's root.

> [!NOTE]
> I know this is a lot of friction, I plan on moving to [WGVK](https://github.com/manuel5975p/WGVK) at some point.


Clone Trinove outside the monorepo.

```bash
git clone https://github.com/Tuyuji/Trinove.git
git clone https://github.com/Tuyuji/Allium.git
cd Allium/leek
dub build
```

## Running

```bash
export SDL_VIDEODRIVER=x11 #Ensure your running X11 as offical dawn builds dont enable Wayland support.
#You can build dawn yourself and enable Wayland support to skip that.

./leek # 1920x1080@60 virtual output, auto socket
./leek --output 2560x1440@144 # custom output spec
./leek --output 1920x1080 --output 1280x720 # multiple outputs
./leek --socket wayland-1
```

Leek runs nested under an existing compositor using SDL3 currently

## License

[MPL-2.0](LICENSE)
