# SwipePads — AI Image Generation Reference Sheet

> **Purpose:** This document provides comprehensive visual and technical specifications for AI image generators to accurately render SwipePads controllers. Use this as a seed/reference when prompting for marketing assets.

---

## 1. PRODUCT IDENTITY

**What SwipePads ARE:**
- Thumb-worn **gaming controllers** for mobile devices
- Curved, ergonomic **C-shaped devices** that wrap around each thumb
- BLE (Bluetooth Low Energy) connected accessories
- Feature **4 physical buttons per pad** (8 total: L1-L4, R1-R4)

**What SwipePads ARE NOT:**
- ❌ Simple rings or bands
- ❌ Finger rings (they go on THUMBS specifically)
- ❌ Flat devices
- ❌ Phone cases or attachments that mount to the phone

---

## 2. PHYSICAL FORM FACTOR — CRITICAL DETAILS

### Overall Shape
- **Primary form:** Curved C-shape / crescent / hook shape
- **Orientation:** Opens toward the fingernail side of the thumb
- **Ergonomic curve:** Follows the natural curve of the thumb's first phalange
- **Size ratio:** Each pad is approximately 40-50mm in height, 30-35mm wide

### Key Structural Elements (numbered in order of visibility)

| # | Component | Description | Visual Signature |
|---|-----------|-------------|------------------|
| 1 | **Touch Tip / LED Cap** | Conductive tip at the top that touches the screen + LED indicator | Glowing/lit element at the apex, often white/cyan |
| 2 | **Main Body Shell** | Curved outer housing, typically bright color (green, yellow) | Smooth matte/glossy finish, vibrant color |
| 3 | **Button Array** | 4 tactile buttons arranged vertically on inner curve | Pink/magenta colored, oval/pill-shaped buttons |
| 4 | **Thumb Cradle** | Soft inner padding where thumb rests | Dark/black soft material, ergonomic contour |
| 5 | **Base Ring** | The band that wraps around the base of the thumb | Blue illuminated ring or solid band |

### Proportions (relative to human hand)
- Total height: ~1.5x the width of a thumb at the base
- Extends from thumb base to just past the first knuckle
- Inner opening: Sized to fit comfortably around an adult thumb (18-25mm diameter)
- Buttons sit on the inner side (palm-facing side when worn)

---

## 3. COLOR SCHEMES & MATERIALS

### Primary Color Variants
1. **Neon Green** — Main marketing color (lime/chartreuse green)
2. **Yellow** — Alternate marketing color (bright canary yellow)
3. **Black** — Premium/stealth variant

### Material Appearance
- **Outer shell:** High-gloss or satin plastic, vibrant colors
- **Button surfaces:** Matte pink/magenta with subtle sheen
- **Inner cradle:** Soft-touch black rubber/silicone
- **Accent lighting:** Blue/cyan LED glow at base, white LED at tip

---

## 4. WEARING POSITION — HOW THEY LOOK IN USE

### Correct Wearing
- One SwipePad on each thumb
- Device curves around the thumb with the LED tip pointing UPWARD
- Buttons face INWARD (toward the palm)
- Thumb TIP remains FREE and exposed to touch the screen
- The open "C" faces the fingernail, allowing free thumb movement

### Hand Position While Gaming
- Both hands hold phone in landscape orientation
- Thumbs rest on-screen for movement/aiming (using touchscreen)
- Index/middle fingers can reach the physical buttons on the pads
- Phone rests in the palm cradle formed by other fingers

### Common WRONG Interpretations to Avoid
| Wrong | Why it's wrong |
|-------|---------------|
| Rings on fingers | SwipePads go on THUMBS only, not other fingers |
| Flat bands | SwipePads are C-shaped/curved, not flat |
| No visible buttons | Must show 4 pill-shaped buttons per pad |
| Covering thumb tip | Thumb tip must be exposed for touchscreen use |
| Single device | Always shown in PAIRS (left and right) |
| Attached to phone | SwipePads attach to THUMBS, not the phone |

---

## 5. TECHNICAL SPECIFICATIONS

### Dimensions (Approximate)
- **Height:** 45mm
- **Width:** 32mm  
- **Depth (curve):** 28mm
- **Inner diameter:** 20-24mm (adjustable/flexible)
- **Weight:** ~15g per pad

### Sensor & Component Layout
- **Top:** Conductive touch tip + status LED
- **Inner curve:** 4x force-sensitive buttons (vertically stacked)
- **Internal:** Accelerometer, gyroscope, vibration motor, BLE module
- **Base:** Charging contacts, LED ring

---

## 6. PROMPT ENGINEERING TEMPLATES

### Basic Product Shot
```
A pair of SwipePads gaming controllers, C-shaped curved devices worn on thumbs. 
Bright [green/yellow] outer shell with 4 pink pill-shaped buttons on inner curve. 
LED tip glowing at apex. Ergonomic black thumb cradle visible. 
Blue illuminated ring at base. Product photography, white background.
```

### In-Use Gaming Shot
```
Close-up of hands holding smartphone in landscape, playing mobile FPS game.
Each thumb wearing a SwipePads controller - curved C-shaped [green/yellow] device 
wrapping around thumb, LED tip pointing up, 4 pink buttons visible on inner curve.
Thumb tips exposed, touching screen. Natural gaming grip position.
```

### Lifestyle/Marketing Shot
```
Person gaming on smartphone with SwipePads thumb controllers.
Two C-shaped [green/yellow] curved gaming pads, one on each thumb.
Device wraps around thumb like a crescent, LED tip at top, buttons on inner curve.
Competitive gaming environment. Dynamic pose showing gameplay focus.
```

### Technical/Exploded View
```
Technical illustration of SwipePads controller components.
C-shaped gaming thumb pad, cutaway view showing: LED tip (top), 
main body shell ([green/yellow]), 4 pill-shaped buttons (pink, inner curve),
internal PCB with accelerometer, soft thumb cradle (black), 
illuminated base ring (blue). Clean technical style.
```

---

## 7. VISUAL REFERENCE CHECKLIST

Before accepting any AI-generated image, verify:

- [ ] **Shape:** C-shaped/crescent curve, NOT a flat ring
- [ ] **Location:** On THUMBS only, not other fingers
- [ ] **Quantity:** Always shown in PAIRS (left + right)
- [ ] **Buttons:** 4 visible pill-shaped buttons per device
- [ ] **LED tip:** Visible glowing element at the apex
- [ ] **Thumb exposure:** Thumb tip is FREE and visible
- [ ] **Size proportion:** Device extends from thumb base past first knuckle
- [ ] **Color accuracy:** Vibrant green/yellow shell, pink buttons, black cradle

---

## 8. NEGATIVE PROMPTS (What to Exclude)

Add these to negative prompts to prevent common errors:

```
simple ring, flat band, finger ring, wedding ring, jewelry ring, 
circular band, thin ring, metal ring, plain ring, 
attached to phone, phone case, phone grip, phone mount,
on index finger, on middle finger, on pinky, on all fingers,
covering thumb tip, closed design, solid cylinder
```

---

## 9. REFERENCE ASSETS

### 3D Model Files (for precise reference)
- STEP format: `Pad.step`
- Parasolid: `Pad.x_t`  
- STL mesh: `model 3d for rendering - Pad.stl`

### GitHub Repository
```
https://github.com/Swipe-Pads/looksAndShapes
```

Contains: Product renders, 3D models, marketing images, technical drawings

---

## 10. BRAND KEYWORDS

When prompting, include these terms for better results:

**Product terms:** SwipePads, thumb controller, thumb-worn, C-shaped, crescent-shaped, curved gaming pad, BLE controller, mobile gaming accessory

**Form descriptors:** ergonomic curve, hook-shaped, wraps around thumb, open-top design, exposed thumb tip

**Visual elements:** LED tip, illuminated base ring, pill-shaped buttons, vibrant shell, soft cradle

**Usage context:** mobile gaming, smartphone gaming, FPS mobile, cloud gaming, competitive mobile gaming

---

*Last updated: December 2025*
*Version: 1.0*
*For internal use and AI image generation reference*
