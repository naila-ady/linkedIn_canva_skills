# Canva Design Generation Skill

## Purpose
This skill governs how Canva designs are built — colors, fonts, layout, spacing. It extracts content from LinkedIn posts and transforms them into visuals that match the post's energy and tone.

## Core Philosophy
The design must FEEL like the post — same energy, same person. Not a generic template. Minimal. Intentional. Distinctive.

---

## Brand Personality

- Professional but approachable
- Modern minimalist — not corporate, not startup-flashy
- Feels like a thought leader, not a marketer

---

## Canvas Specification

```
Size:         1080x1080px (LinkedIn square — best reach)
Output:       PNG, high resolution
Margins:      80px minimum all sides
Safe zone:    920x920px usable area
Max words:    20 words total on canvas
```

---

## Color Palette (Tone-Based Selection)

| Post Tone | Background | Text Color | Accent |
|-----------|------------|------------|--------|
| Motivational | #0D0D0D Deep Black | #FAF9F6 Warm White | #D4AC0D Gold |
| Educational | #1B4F72 Deep Blue | #FAF9F6 Warm White | #FFFFFF White |
| Personal story | #FAF9F6 Warm White | #0D0D0D Black | #1E8449 Green |
| Controversial | #0D0D0D Deep Black | #FFFFFF Pure White | none |
| Achievement | #1B4F72 Deep Blue | #FAF9F6 Warm White | #D4AC0D Gold |

### Color Rules
- Maximum 2 colors per design (never more)
- Accent color touches max 10% of canvas
- Background + text must pass contrast ratio 4.5:1 minimum
- No gradient rainbow backgrounds ever

---

## Typography

```
Headline font:  Montserrat Bold      (fallback: Playfair Display)
Body font:      Inter Regular        (fallback: Lato)

Headline size:  64-80px
Subtext size:   28-34px
Handle size:    20px
```

### Typography Rules
- Never more than 2 font families
- Never more than 2 font sizes
- Never all-caps for body text
- Never mix center-align and left-align
- Font size hierarchy: Big headline → Small subtext (never equal)

---

## Layout Templates by Tone

### Motivational Layout
```
Top 30%     → Empty breathing room
Center      → HEADLINE, bold, left-aligned
Below       → Thin accent color line
Below       → SUBTEXT, lighter weight
Bottom right → Handle, small
```

### Educational Layout
```
Left 60%    → HEADLINE top, SUBTEXT below
Right 40%   → Single relevant icon, large, low opacity
Bottom left → Handle
```

### Personal Story Layout
```
Full canvas → Quote style
Center      → Large opening quote mark in accent color
Below       → HEADLINE as quote text
Bottom center → Name/handle
```

### Controversial Layout
```
Center canvas → HEADLINE only, huge font
Nothing else  → Except handle bottom right
Colors        → Pure black and white, zero decoration
```

### Achievement Layout
```
Asymmetric   → Headline left-aligned, large
Bottom strip → Accent color bar
Over strip   → Subtext in contrast color
Top right    → Subtle geometric shape
```

---

## Design Extraction from Post

Before designing, extract from LinkedIn post:

```
HEADLINE  → First line of post (max 8 words, trim if needed)
SUBTEXT   → One key insight or stat from post body
TONE      → motivational / educational / personal / controversial / achievement
HANDLE    → LinkedIn name or @handle
```

---

## Canva MCP Execution Sequence

```
Step 1: create_design(width=1080, height=1080)

Step 2: set_background(color=[from palette])

Step 3: add_text(
          content=[HEADLINE],
          font="Montserrat Bold",
          size=[64-80px],
          color=[text color],
          position=[based on layout]
        )

Step 4: add_text(
          content=[SUBTEXT],
          font="Inter Regular",
          size=[28-34px],
          color=[text color, 80% opacity],
          position=[below headline]
        )

Step 5: [If layout requires] add_shape or add_icon (max 1 element)

Step 6: add_text(
          content=[@handle],
          font="Inter Regular",
          size=20px,
          color=[text color, 60% opacity],
          position=[bottom right, x=920, y=980]
        )

Step 7: export_design(format="PNG", quality="high")
```

---

## Design Anti-Rules (NEVER Do These)

- ❌ Never use Canva's auto-suggested layouts
- ❌ Never add more than 1 icon/graphic element
- ❌ Never use stock photos of people
- ❌ Never use gradient or rainbow backgrounds
- ❌ Never center-align everything
- ❌ Never add decorative borders or frames
- ❌ Never exceed 20 words total on canvas
- ❌ Never make it look like a default Canva template
- ❌ Never override defined font pair with random fonts

---

## Design Quality Checklist

Before finalizing, verify:

- [ ] Only 2 colors used?
- [ ] Headline under 8 words?
- [ ] Total words on canvas under 20?
- [ ] Margins at least 80px all sides?
- [ ] Does NOT look like a default Canva template?
- [ ] Font pair is Montserrat Bold + Inter Regular?
- [ ] Layout matches post tone from table above?
- [ ] Single focal point — eye knows where to go first?

---

## Position Guidelines (1080x1080 canvas)

### Safe Zone Coordinates
- **Top margin:** y = 80
- **Bottom margin:** y = 1000
- **Left margin:** x = 80
- **Right margin:** x = 1000
- **Center X:** x = 540
- **Center Y:** y = 540

### Standard Positions by Layout

**Motivational:**
- Breathing room: Top 324px (30%)
- Headline: x=80, y=400
- Accent line: x=80, y=520, width=300, height=4
- Subtext: x=80, y=560
- Handle: x=920, y=980 (right-aligned)

**Educational:**
- Headline: x=80, y=150
- Subtext: x=80, y=280
- Icon: x=700, y=300, size=300x300, opacity=0.3
- Handle: x=80, y=980 (left-aligned)

**Personal Story:**
- Quote mark: x=540, y=300 (centered)
- Headline: x=540, y=450 (centered)
- Handle: x=540, y=900 (centered)

**Controversial:**
- Headline: x=540, y=540 (centered, large)
- Handle: x=920, y=980 (right-aligned)

**Achievement:**
- Headline: x=80, y=200
- Accent bar: x=0, y=850, width=1080, height=150
- Subtext: x=80, y=880 (over bar)
- Shape: x=900, y=100, size=150x150
- Handle: x=920, y=980 (right-aligned)

---

## Output Requirements

Return:
1. **PNG file** exported from Canva (1080x1080)
2. **Design summary** with:
   - Colors used
   - Fonts used
   - Layout template applied
   - Final headline and subtext
