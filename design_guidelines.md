# Design Guidelines: A7Brilhooo Estética Automotiva

## Design Approach

**Hybrid Approach**: Automotive Luxury meets Material Design utility patterns

Drawing inspiration from premium automotive brands (Mercedes-Benz digital experiences, Tesla's minimalism) combined with Material Design's form patterns for reliability and usability. The existing black/white aesthetic will be enhanced with strategic accent colors and professional photography.

**Core Principles**:
- Premium automotive aesthetic with professional trust signals
- Effortless booking experience with clear visual hierarchy
- Mobile-first responsive design for on-the-go customers
- Consistent dark mode implementation throughout

## Color Palette

**Dark Mode (Primary)**:
- Background: 0 0% 7% (deep charcoal)
- Surface: 0 0% 12% (elevated dark)
- Primary: 0 0% 100% (pure white - brand color)
- Accent: 45 90% 55% (vibrant gold - premium automotive touch)
- Text Primary: 0 0% 98%
- Text Secondary: 0 0% 65%
- Border: 0 0% 20%
- Success: 142 70% 45%
- Error: 0 72% 51%

**Light Mode**:
- Background: 0 0% 98%
- Surface: 0 0% 100%
- Primary: 0 0% 9%
- Accent: 45 90% 45%
- Text Primary: 0 0% 9%
- Text Secondary: 0 0% 40%
- Border: 0 0% 88%

## Typography

**Font Families** (via Google Fonts):
- Headlines: 'Oswald', sans-serif (600, 700) - Bold, automotive-inspired
- Body: 'Inter', sans-serif (400, 500, 600) - Clean, highly readable
- Accent/Numbers: 'Rajdhani', sans-serif (500, 700) - Technical, modern

**Scale**:
- Hero: text-6xl (60px) md:text-7xl (72px) font-bold
- H1: text-4xl (36px) md:text-5xl (48px) font-semibold
- H2: text-3xl (30px) md:text-4xl (36px) font-semibold
- H3: text-2xl (24px) font-medium
- Body: text-base (16px) leading-relaxed
- Small: text-sm (14px)
- Caption: text-xs (12px)

## Layout System

**Spacing Primitives**: Use tailwind units of 2, 4, 8, 12, 16, 20, 24 for consistent rhythm
- Component padding: p-4, p-6, p-8
- Section spacing: py-16, py-20, py-24
- Grid gaps: gap-4, gap-6, gap-8
- Element margins: mb-2, mb-4, mb-8

**Grid System**:
- Container: max-w-7xl mx-auto px-4
- Form container: max-w-2xl
- Admin panel: max-w-6xl
- Mobile: Single column, stack all elements
- Tablet (md:): 2-column layouts for service cards
- Desktop (lg:): 3-column for features, 2-column for forms with context

## Component Library

**Navigation**:
- Sticky header with backdrop-blur-md bg-black/90
- Logo: Oswald font, tracking-wider, text-2xl
- Mobile: Hamburger menu with slide-in drawer
- Admin access: Subtle icon button top-right

**Hero Section**:
- Full-width image: High-quality car detailing action shot (water beads on glossy paint, professional polishing)
- Overlay: bg-gradient-to-r from-black/80 to-black/40
- Height: min-h-[70vh]
- Content: Centered, max-w-4xl
- CTA: Large buttons with backdrop-blur background when over images

**Booking Form**:
- Card elevation: shadow-2xl with subtle border
- Input fields: Rounded-lg (8px), with left-aligned Font Awesome icons
- Icon color: Accent gold on focus
- Floating labels or persistent placeholders
- Form validation: Inline error messages in red
- Submit button: Full-width, bg-accent (gold), text-black, font-semibold
- Hover state: Slight scale transform (hover:scale-[1.02])

**Service Selection**:
- Visual service cards with icons before standard booking
- Grid layout: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Each card: Image thumbnail, service name, duration, description
- Selected state: Border-2 border-accent with subtle glow

**Admin Panel**:
- Clean table design with alternating row colors
- Sticky header for scrolling
- Action buttons: Green (edit), Red (delete), compact sizing
- Inline editing with save/cancel actions
- Search/filter bar at top
- Statistics cards: Total bookings, today's appointments, pending confirmations

**Data Display**:
- Tables: Striped rows, hover:bg-surface-lighter
- Status badges: Rounded-full px-3 py-1 with status colors
- Date/time formatting: Clear, localized (pt-BR)

**Footer**:
- 3-column layout: About, Services, Contact
- Social media icons with hover:text-accent
- Newsletter signup: Inline form
- Business hours, phone with WhatsApp integration
- Trust indicators: Years in business, satisfied customers count

## Images

**Hero Image**: 
High-resolution automotive detailing photograph - close-up of water beading on freshly polished black car paint with professional lighting, positioned as full-width background with gradient overlay

**Service Section Images**: 
6 professional photos showing different services in action - polishing, motor cleaning, interior detailing, headlight restoration - arranged in service cards grid

**Testimonial Section**: 
Before/after slider images showing transformation of vehicles

**Footer Background**: 
Subtle texture or pattern of car detailing tools in very low opacity

## Animations

**Minimal & Purposeful Only**:
- Page load: Fade-in for hero content (0.6s ease)
- Form submission: Button loading spinner
- Card hover: Subtle scale (1.02) and shadow increase
- Admin table: Smooth row deletion with fade-out
- No scroll animations, no parallax effects
- Transitions: transition-all duration-200 ease-in-out for interactive elements

## Accessibility & Quality

- WCAG AA contrast ratios maintained in both modes
- Focus rings: ring-2 ring-accent ring-offset-2 ring-offset-background
- Form labels: Always visible or properly associated
- Alt text: Descriptive for all service images
- Keyboard navigation: Full support with visible focus states
- Error messages: Clear, specific, actionable
- Loading states: Skeleton screens for data fetching
- Touch targets: Minimum 44x44px on mobile