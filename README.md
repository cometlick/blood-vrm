# blood_vrm — VRM library for the Blood language
![blood_vrm preview](preview.png)
A reusable Blood package that loads VRM/GLB models and renders them with a
software rasterizer. No GPU, no external packages — PNG decoding is ours,
inflate comes from `std.compress.deflate`.

## API

```blood
let model = load_model(file_bytes)?          // loader.blood
let posed = skin_model(model, arms_down_pose()) // pose.blood
let canvas = canvas_new(1080, 1920, 30, 16, 24) // render.blood
draw_model(mut canvas, model, posed, Camera {
    cx: 540.0, cy: 1640.0, scale: 730.0,
    angle: 3.14159, bob: 0.0,
    shade_strength: 0.38, warm: 0.8,
})
// canvas.rgb is RGB24, row-major
```

- `load_model(data: [u8]) -> Model` — parses the GLB JSON chunk, accessors
  and bufferViews; POSITION/NORMAL/TEXCOORD_0/JOINTS_0/WEIGHTS_0; u8/u16/u32
  indices; materials (baseColorTexture, baseColorFactor, alphaMode,
  alphaCutoff, doubleSided); nodes/hierarchy; skins + inverse bind matrices.
  Only textures referenced by a material's baseColorTexture are decoded.
- `decode_png(data) -> Texture` (`png.blood`) — 8/16-bit PNG, colour types
  0/2/3/4/6, palette + tRNS, all filters, non-interlaced. `sample_tex` is
  bilinear with repeat wrap.
- `skin_model(model, pose) -> Vec<Vertex>` — CPU skinning. A pose is a list
  of `bone_rot(name, ax, ay, az, angle)` applied in each bone's local space.
  `arms_down_pose()` is the natural standing pose for VRoid rigs (upper arms
  down, relaxed finger curl).
- `draw_model(mut canvas, model, verts, camera)` — perspective-correct UV
  interpolation, bilinear texture sampling, alpha cutout (MASK), a
  back-to-front blend pass (BLEND: eyeline/lashes/brows/highlight), depth
  buffer, soft MToon-ish directional shading with a warm grade.

## Demo

`main.blood` renders a model with text beats, raw RGB24 to stdout:

```sh
blood build --release -o /tmp/blood-vrm-demo
/tmp/blood-vrm-demo MODEL.vrm 240 2 | ffmpeg -f rawvideo -pix_fmt rgb24 \
  -s 2160x3840 -r 60 -i - -vf scale=1080:1920:flags=lanczos out.mp4
```

Args: model path, frame count, supersample factor (1 or 2; 2 = render
2160x3840 and downscale for antialiasing).

## Tests

```sh
blood check && blood test && blood lint
```

## Honest limits

- No morph targets / expressions, no spring bones, no look-at.
- MToon is approximated (soft directional shade + warm grade), not the real
  shader: no shade texture, rim light, or outline pass.
- Backface culling is not applied (all triangles drawn, depth-tested);
  correct for these models, slightly wasteful.
- Interlaced PNGs and JPEG textures are not decoded.
- One UV set (TEXCOORD_0); node matrix transforms on mesh nodes are ignored
  (skinned VRM models carry identity mesh nodes).
- CPU rasterizer: ~1 frame in well under a second at 1080x1920 for a
  25k-triangle model on Muse's Linux computer; 2x supersampling costs ~4x.
