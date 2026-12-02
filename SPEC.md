# St. Mary's Classes - Landing Page Specification

## 1. Concept & Vision

A premium, conversion-focused landing page for St. Mary's Classes—an established coaching institute in Kalyan offering comprehensive coaching for 8th-10th State Board, 11th-12th Science, NEET & JEE preparation. The page exudes academic excellence, trust, and modern pedagogy while maintaining warmth and approachability. It should feel like a gateway to a brighter future, inspiring confidence in parents and students alike.

## 2. Design Language

### Aesthetic Direction
Inspired by leading EdTech platforms—clean, sophisticated, with subtle depth. Think Linear meets Coursera: premium glassmorphism, refined gradients, and generous whitespace that communicates quality education.

### Color Palette
- **Primary**: `#1E3A8A` (Deep Blue - trust, intellect)
- **Secondary**: `#3B82F6` (Bright Blue - energy, aspiration)
- **Accent**: `#F59E0B` (Amber Gold - excellence, achievement)
- **Background**: `#F8FAFC` (Off-white - clean, spacious)
- **Dark BG**: `#0F172A` (Navy - premium, serious)
- **Text Primary**: `#1E293B` (Dark slate)
- **Text Secondary**: `#64748B` (Muted slate)
- **Glass**: `rgba(255, 255, 255, 0.7)` with backdrop blur

### Typography
- **Headings**: "Plus Jakarta Sans" (Google Font) - Modern, geometric, confident
- **Body**: "Inter" (Google Font) - Clean, highly readable
- **Scale**: 
  - Hero: 72px/80px
  - H2: 48px
  - H3: 32px
  - Body: 18px
  - Small: 14px

### Spatial System
- Base unit: 8px
- Section padding: 120px vertical (desktop), 80px (mobile)
- Container max-width: 1280px
- Card border-radius: 24px
- Button border-radius: 12px

### Motion Philosophy
- **Entrance**: Fade-up with stagger (opacity 0→1, translateY 30px→0, 600ms ease-out, 100ms stagger)
- **Scroll Reveal**: Elements animate in as they enter viewport
- **Hover**: Scale 1.02-1.05 with shadow lift, 300ms ease
- **Ambient**: Subtle floating animations on decorative elements, gradient shifts
- **Microinteractions**: Button press effects, form field focus animations

### Visual Assets
- Icons: Lucide Icons or custom SVG
- Decorative: Gradient orbs, mesh gradients, subtle grid patterns
- Images: Placeholder with gradient backgrounds (no external images needed)

## 3. Layout & Structure

### Page Flow
1. **Sticky Navbar** - Transparent → solid on scroll, logo + nav + CTA
2. **Hero Section** - Bold headline, subtext, dual CTAs, floating badges/stats
3. **Social Proof Bar** - Stats, ratings, trust indicators
4. **Programs Section** - Course cards with hover effects
5. **Why Choose Us** - Feature grid with icons
6. **Product Showcase** - Interactive tabs showing different programs
7. **Benefits Section** - Side-by-side layout with visual
8. **Testimonials** - Carousel/grid with real reviews
9. **Pricing** - Clear pricing cards for different programs
10. **FAQ** - Accordion with smooth animations
11. **Final CTA** - Strong conversion section
12. **Footer** - Contact info, links, map reference

### Responsive Strategy
- Mobile-first approach
- Breakpoints: 640px, 768px, 1024px, 1280px
- Stack layouts on mobile, grid on desktop
- Touch-friendly tap targets (min 44px)

## 4. Features & Interactions

### Navbar
- Transparent on top, becomes solid white with shadow on scroll
- Mobile hamburger menu with slide-in drawer
- Smooth scroll to sections on nav click
- Active state highlighting based on scroll position

### Hero Section
- Animated gradient background with subtle movement
- Floating achievement badges with pulse animation
- Primary CTA: "Start Your Journey" (amber)
- Secondary CTA: "View Programs" (outline)
- Stats counter animation on load

### Program Cards
- Hover: lift with shadow, accent border appears
- Click: expands or navigates (here, shows modal-like detail)
- Each card has icon, title, description, key highlights

### Testimonials
- Auto-rotating carousel with pause on hover
- Manual navigation dots
- Quote styling with decorative marks
- Student name, class, with subtle avatar placeholder

### FAQ Accordion
- Smooth height animation on expand/collapse
- Plus → minus icon rotation
- Only one open at a time

### Contact CTA Buttons
- All trigger WhatsApp or phone call
- Floating WhatsApp button (bottom-right)

## 5. Component Inventory

### Buttons
- **Primary**: Amber background, dark text, shadow, hover scale + glow
- **Secondary**: Transparent with border, hover fill
- **Ghost**: Text only with underline animation

### Cards
- Glass effect with white/transparent bg
- Subtle border
- Hover: lift + accent glow

### Badges
- Pill-shaped, small
- Various colors for different tags (New, Popular, Limited)

### Input Fields
- Rounded, generous padding
- Focus: border color change + subtle glow
- Error state: red border + message

### Accordion Item
- Question with icon
- Expandable answer area
- Smooth transitions

## 6. Technical Approach

- **Single HTML file** with embedded CSS and vanilla JavaScript
- **CSS**: Custom properties, Flexbox, Grid, animations, media queries
- **JS**: Intersection Observer for scroll reveals, event listeners for interactions
- **No external frameworks** - pure HTML/CSS/JS for maximum performance
- **Icons**: Inline SVGs for reliability
- **Fonts**: Google Fonts CDN (Plus Jakarta Sans, Inter)
