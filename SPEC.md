# ASCII Art Converter - Specification

## 1. Project Overview
- **Project name**: ASCII Art Converter
- **Type**: Single-page web application
- **Core functionality**: Convert uploaded images to ASCII art in real-time with optional animated ASCII background
- **Target users**: Anyone wanting to create ASCII art from images

## 2. UI/UX Specification

### Layout Structure
- **Header**: Fixed top bar with title and toggle
- **Main content**: Centered container with upload area and ASCII output
- **No footer** - clean, immersive design

### Responsive Breakpoints
- Mobile: < 768px (stacked layout, smaller ASCII output)
- Desktop: >= 768px (full experience)

### Visual Design

#### Color Palette
- **Background**: `#0a0a0f` (deep dark)
- **Surface**: `#12121a` (card backgrounds)
- **Primary accent**: `#00ff88` (neon green - terminal aesthetic)
- **Secondary accent**: `#ff006e` (hot pink for highlights)
- **Tertiary**: `#00d4ff` (cyan for interactive elements)
- **Text primary**: `#e0e0e0`
- **Text muted**: `#666680`

#### Typography
- **Title font**: "Orbitron", sans-serif (futuristic/tech)
- **Body/ASCII font**: "JetBrains Mono", monospace
- **Heading sizes**: 
  - H1: 2.5rem (mobile: 1.8rem)
  - H2: 1.5rem
- **ASCII output**: 8px (mobile: 4px) - scales down on smaller screens

#### Spacing System
- Container max-width: 1200px
- Section padding: 2rem
- Card padding: 1.5rem
- Element gaps: 1rem

#### Visual Effects
- Glowing border on focused elements (`box-shadow` with accent colors)
- Scanline overlay effect on ASCII output (CSS pseudo-element)
- Subtle grain texture on background
- Pulsing glow animation on title
- Fade-in animations on content load

### Components

#### Header
- Logo/title on left: "ASCII CONVERTER" with glowing text effect
- Toggle switch on right: "Background" label with sliding toggle
- Height: 70px
- Background: semi-transparent with blur

#### Upload Area
- Dashed border container (2px dashed primary accent)
- Icon: Upload cloud or image icon (SVG or Unicode)
- Text: "Drop image here or click to upload"
- Subtext: "Supports PNG, JPG, GIF"
- Hover state: Border solid, background glow
- Active/dragover: Intensified glow effect

#### ASCII Output Display
- Black background with slight green tint
- Monospace font rendering
- Scanline overlay effect
- Horizontal scroll if needed
- Min-height: 300px
- Max-width: 100%
- Line-height: 0.6 (to maintain aspect ratio)

#### Controls Panel (below upload)
- Width slider: Range 50-200 characters wide
- Invert toggle: Flip brightness to dark-on-light
- Character set selector: Simple vs Complex

#### Toggle Switch (Background)
- Sliding pill design
- Off state: Gray track
- On state: Primary accent glow
- Smooth transition animation

#### ASCII Background Layer
- Full-screen behind main content
- Animated ASCII pattern (falling characters or noise)
- Only visible when toggle is ON
- Low opacity (0.03-0.05) for subtle effect

## 3. Functionality Specification

### Core Features

1. **Image Upload**
   - Click to open file picker
   - Drag and drop support
   - Accepts: image/png, image/jpeg, image/gif, image/webp
   - Validates file type before processing
   - Shows loading state during conversion

2. **ASCII Conversion**
   - Load image to canvas
   - Resize based on width setting
   - Convert to grayscale
   - Map each pixel to ASCII character based on brightness
   - Character mapping (dark to light):
     - Simple set: ` .:-=+*#%@`
     - Complex set: ` .'`^",:;Il!i><~+_-?][}{1)(|\/tfjrxnuvczXYUJCLQ0OZmwqpdbkhao*#MW&8%B@$`
   - Render to pre-formatted text block

3. **Background Toggle**
   - Stores preference in localStorage
   - Animated enable/disable
   - Default: OFF

4. **Controls**
   - Width: 50-200 chars (default: 100)
   - Invert: boolean toggle (default: false)
   - Character set: "simple" or "complex" (default: simple)

### User Interactions
- Click upload area → file picker opens
- Drag file over upload → visual feedback
- Drop file → starts conversion
- Adjust width slider → live preview update
- Toggle invert → live preview update
- Toggle background → immediate effect
- Toggle charset → live preview update

### Edge Cases
- Very large images: Resize before processing (max 800px width)
- Invalid file type: Show error message, don't process
- Empty/corrupt image: Show error message
- Mobile: Disable background animation for performance

## 4. Acceptance Criteria

1. ✓ Page loads with dark theme and glowing title
2. ✓ Upload area is visible and has dashed border
3. ✓ Can click upload area to select image file
4. ✓ Can drag and drop image onto upload area
5. ✓ Image converts to ASCII art within 2 seconds
6. ✓ ASCII output displays in monospace font with scanline effect
7. ✓ Width slider changes ASCII output width in real-time
8. ✓ Invert toggle reverses character mapping
9. ✓ Character set toggle switches between simple/complex sets
10. ✓ Background toggle shows/hides animated ASCII background
11. ✓ Responsive: Works on mobile and desktop
12. ✓ Visual design matches specified colors and effects
