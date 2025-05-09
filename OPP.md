# 📐 Orthogonal Projection Plane (OPP)

![image](https://github.com/user-attachments/assets/1026a70b-ff99-41b2-9f13-275a9fd8cf71)

The **Orthogonal Projection Plane** (OPP) is a Geometry Node-powered helper included with MekTools. It was originally designed to assist in visual VFX layout for **Final Fantasy XIV’s VFX Editor**, but it’s equally useful for **Blender-based visual FX prototyping** or scene composition.

This feature can be spawned from:
> `Shift + A` → `Curve` → `Projection Plane`

It creates a dynamically adjustable geometry plane along a curve, perfect for aligning visual effects, projecting screen-space elements, or stylized motion designs.

---

## 🎛️ OPP Settings Breakdown

| Setting             | Description |
|---------------------|-------------|
| **Width**           | Controls the thickness of the plane perpendicular to the curve. Useful for widening or narrowing the projection surface. |
| **Resolution**      | Number of subdivisions along the curve. Higher values make the curve smoother but increase geometry complexity. |
| **Offset Rotation X/Y/Z** | Rotates the entire plane along its respective axis. Helpful for adjusting the orientation of the projection. |
| **UV Offset**       | Offsets the UV mapping along X and Y to control how textures are displayed across the surface. |
| **Segments**        | Splits the plane into evenly sized UV islands. This enables repeating textures across segments — useful for tiling effects or animated scrolling UVs. |

---

## 🧩 Use Cases

- 🔥 **FFXIV VFX Editor**: Perfect for projecting effects like beams, cones, and elemental traces that follow a path.
- 💡 **Blender VFX Prototyping**: Ideal for testing visual effects, shader previews, or animated materials on curves.
- 🎞️ **Texture-driven animations**: UV offset and segmentation allow complex, layered VFX to be simulated in real-time.

---

## 🧰 Tips

- Use the `Segments` value to control how many times your texture repeats across the curve.
- Adjust `Resolution` based on curve length and required fidelity.
- Combine with animated UVs for procedural trail effects or energy beams.