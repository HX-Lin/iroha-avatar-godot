# iroha-avatar-godot

Godot 4.7 transparent Wayland 3D VRM companion frontend (**Sakayori Iroha**) with:
- **`ClothXPBD.gd`**: Real-time XPBD vertex soft-cloth simulation for wide bell sleeves with gravity drape and torso/arm/leg/keytar collision.
- **`tools/optimize_vrm_cloth.py`**: Automated VRM optimizer (`iroha.vrm` -> `iroha_softcloth.vrm`) that culls occluded interior skin, adds 8 waist-hung `SoftSkirt` SpringBone chains, detaches `IrohaWideSleeves`, and converts the keytar prop to snug Spine-local geometry.
- **Keytar OBB/IK Avoidance & Mount Modes**: Real-time analytical arm-vs-keytar solver plus `front` / `back` / `hidden` toggle (`G` key or WebSocket `{"type":"keytar_mode","mode":"back"}`).
- **`scripts/wayland_pet_proxy.py`**: Top-left anchored Wayland layer-shell proxy with alpha-silhouette input passthrough.

## Usage
1. Place your `.vrm` at `assets/models/iroha.vrm` and run:
   ```bash
   python3 tools/optimize_vrm_cloth.py
   ```
2. Open or run with Godot 4.7+:
   ```bash
   godot4 --path .
   ```

Part of the [iroha-desk](https://github.com/HX-Lin/iroha-desk) ecosystem.
