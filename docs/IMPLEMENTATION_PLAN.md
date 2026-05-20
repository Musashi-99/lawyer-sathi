# Lawyer Sathi Platform Transformation - Implementation Plan

> **Goal:** Transform Lawyer Sathi from a futuristic mobile app concept into a real premium legal-tech web platform that feels like Stripe, Linear, or Notion — trustworthy, operational, enterprise-grade, and production-ready.

**Architecture:** Clean, professional SaaS layouts with full-width responsive desktop-first design. Use modern legal-tech aesthetics: clean white/light surfaces, subtle navy accents, premium spacing, elegant typography, thin borders, soft shadows, structured layouts. No mobile mockups, no floating phones, no sci-fi elements.

**Tech Stack:** Vanilla HTML5, CSS3 (with CSS custom properties), Vanilla JavaScript. No frameworks - keep it lightweight and production-ready.

---

## Current State Analysis

The project currently has:
- `Lawyer Sathi.html` - redirect to index.html
- `index.html` - landing page with futuristic mobile app aesthetics
- `auth.html` - dark sci-fi themed authentication flow
- `user-dashboard.html` - SaaS-style dashboard (already decent foundation)
- `lawyer-dashboard.html` - lawyer operations dashboard
- `lawyer-sos-console.html` - emergency console with glowing effects
- `lawyer-profile.html` - lawyer profiles
- `subscription.html` - subscription management
- `video-call.html` - video call interface
- `admin-panel.html` - admin controls
- `styles.css` - shared design tokens

## Target Transformation

### Design Direction Change
- **FROM:** Futuristic mobile app concept, sci-fi HUD UI, dark themes, floating phones, cyberpunk aesthetics
- **TO:** Real premium legal-tech web platform, clean SaaS layouts, light themes, browser-native, enterprise-grade

### Inspiration References
- **Trust & Professional:** Stripe, Notion, Linear, Vercel, Clerk, HubSpot
- **Operational Feel:** Banking dashboards, CRM systems, legal case management platforms

---

## File Structure

### Core Files (Modify)
1. `index.html` - Complete redesign of landing page
2. `auth.html` - Transform from dark sci-fi to premium SaaS onboarding
3. `user-dashboard.html` - Enhance existing SaaS structure
4. `lawyer-dashboard.html` - Transform to operations console style
5. `lawyer-sos-console.html` - Transform to operational emergency dashboard
6. `admin-panel.html` - Simplify to enterprise monitoring style
7. `styles.css` - Update design tokens for new visual system

### Supporting Files (Minor updates)
- `lawyer-profile.html` - Update styling
- `subscription.html` - Update styling
- `video-call.html` - Update styling

---

## Visual System Specification

### Color Palette (Light Theme Primary)
```css
--bg-primary: #ffffff
--bg-secondary: #f8fafc
--bg-tertiary: #f1f5f9
--surface: #ffffff
--surface-hover: #f8fafc
--navy-900: #0f172a
--navy-800: #1e293b
--navy-700: #334155
--navy-600: #475569
--accent: #3b82f6
--accent-light: #60a5fa
--accent-subtle: #dbeafe
--gold: #d4a853
--gold-light: #f0d78c
--text-primary: #0f172a
--text-secondary: #475569
--text-tertiary: #64748b
--border: #e2e8f0
--border-light: #f1f5f9
--success: #10b981
--warning: #f59e0b
--error: #ef4444
```

### Typography
- **Display/Headings:** "Plus Jakarta Sans" or "Inter" - clean, geometric, modern
- **Body:** "Inter" - highly readable, professional
- **Monospace (data):** "JetBrains Mono" or "SF Mono" - for numbers, code

### Spacing System
- Base unit: 4px
- Scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96
- Container max-width: 1280px
- Dashboard content max-width: 1400px

### Shadows (Subtle)
```css
--shadow-xs: 0 1px 2px 0 rgb(0 0 0 / 0.05)
--shadow-sm: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1)
--shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1)
--shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)
--shadow-card: 0 1px 3px rgba(0,0,0,0.05), 0 1px 2px rgba(0,0,0,0.03)
```

### Border Radius
- Small (buttons, inputs): 6px
- Medium (cards): 8px
- Large (panels): 12px
- XL (modals): 16px
- Full (pills): 9999px

---

## Task 1: Update Global Design Tokens (styles.css)

**Files:**
- Modify: `styles.css` (complete rewrite with new visual system)

- [ ] **Step 1: Write the CSS foundation with new design system**

Replace entire styles.css with:

```css
/* ========================================
   Lawyer Sathi — Premium Legal-Tech Design System
   Clean, trustworthy, enterprise-grade aesthetics
   ======================================== */

:root {
  /* Primary Colors */
  --navy-950: #020617;
  --navy-900: #0f172a;
  --navy-800: #1e293b;
  --navy-700: #334155;
  --navy-600: #475569;
  --navy-500: #64748b;
  --navy-400: #94a3b8;
  --navy-300: #cbd5e1;
  --navy-200: #e2e8f0;
  --navy-100: #f1f5f9;
  --navy-50: #f8fafc;

  /* Accent Colors */
  --accent-600: #2563eb;
  --accent-500: #3b82f6;
  --accent-400: #60a5fa;
  --accent-300: #93c5fd;
  --accent-200: #bfdbfe;
  --accent-100: #dbeafe;
  --accent-50: #eff6ff;

  /* Success */
  --success-600: #059669;
  --success-500: #10b981;
  --success-100: #d1fae5;
  --success-50: #ecfdf5;

  /* Warning */
  --warning-600: #d97706;
  --warning-500: #f59e0b;
  --warning-100: #fef3c7;
  --warning-50: #fffbeb;

  /* Error */
  --error-600: #dc2626;
  --error-500: #ef4444;
  --error-100: #fee2e2;
  --error-50: #fef2f2;

  /* Gold Accent (Premium feel) */
  --gold-600: #b45309;
  --gold-500: #d4a853;
  --gold-400: #f0d78c;
  --gold-100: #fef3c7;

  /* Background Scale */
  --bg-primary: #ffffff;
  --bg-secondary: #f8fafc;
  --bg-tertiary: #f1f5f9;

  /* Text Colors */
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --text-tertiary: #64748b;
  --text-muted: #94a3b8;

  /* Borders */
  --border-primary: #e2e8f0;
  --border-secondary: #f1f5f9;
  --border-strong: #cbd5e1;

  /* Shadows */
  --shadow-xs: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-sm: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
  --shadow-card: 0 1px 3px rgba(0,0,0,0.05), 0 1px 2px rgba(0,0,0,0.03);
  --shadow-elevated: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);

  /* Typography */
  --font-sans: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-display: "Plus Jakarta Sans", "Inter", sans-serif;
  --font-mono: "JetBrains Mono", "SF Mono", "Monaco", monospace;

  /* Spacing */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;
  --space-20: 80px;
  --space-24: 96px;

  /* Border Radius */
  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-full: 9999px;

  /* Layout */
  --container-max: 1280px;
  --content-max: 1400px;
  --sidebar-width: 256px;
  --topbar-height: 64px;

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-base: 200ms ease;
  --transition-slow: 300ms ease;
}

/* ========================================
   Base Styles
   ======================================== */

*, *::before, *::after {
  box-sizing: border-box;
}

* {
  margin: 0;
  padding: 0;
}

html {
  font-family: var(--font-sans);
  font-size: 16px;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-feature-settings: "cv11", "ss01";
}

body {
  font-family: var(--font-sans);
  color: var(--text-primary);
  background: var(--bg-primary);
  min-height: 100vh;
}

/* Typography */
h1, h2, h3, h4, h5, h6 {
  font-family: var(--font-display);
  font-weight: 600;
  letter-spacing: -0.02em;
  line-height: 1.2;
}

h1 { font-size: 2.5rem; }
h2 { font-size: 2rem; }
h3 { font-size: 1.5rem; }
h4 { font-size: 1.25rem; }
h5 { font-size: 1.125rem; }
h6 { font-size: 1rem; }

p {
  color: var(--text-secondary);
}

a {
  color: var(--accent-600);
  text-decoration: none;
  transition: color var(--transition-fast);
}

a:hover {
  color: var(--accent-500);
}

/* ========================================
   Layout Components
   ======================================== */

.container {
  max-width: var(--container-max);
  margin: 0 auto;
  padding: 0 var(--space-6);
}

.container-narrow {
  max-width: 960px;
  margin: 0 auto;
  padding: 0 var(--space-6);
}

.grid {
  display: grid;
  gap: var(--space-6);
}

.grid-2 { grid-template-columns: repeat(2, 1fr); }
.grid-3 { grid-template-columns: repeat(3, 1fr); }
.grid-4 { grid-template-columns: repeat(4, 1fr); }

.flex {
  display: flex;
}

.flex-col {
  flex-direction: column;
}

.items-center {
  align-items: center;
}

.justify-between {
  justify-content: space-between;
}

.gap-2 { gap: var(--space-2); }
.gap-3 { gap: var(--space-3); }
.gap-4 { gap: var(--space-4); }
.gap-6 { gap: var(--space-6); }

/* ========================================
   Components
   ======================================== */

/* Buttons */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  padding: 10px 16px;
  font-size: 0.875rem;
  font-weight: 500;
  border-radius: var(--radius-sm);
  border: 1px solid transparent;
  cursor: pointer;
  transition: all var(--transition-fast);
  white-space: nowrap;
}

.btn-primary {
  background: var(--navy-900);
  color: white;
  border-color: var(--navy-900);
}

.btn-primary:hover {
  background: var(--navy-800);
  border-color: var(--navy-800);
  color: white;
}

.btn-secondary {
  background: white;
  color: var(--text-primary);
  border-color: var(--border-primary);
}

.btn-secondary:hover {
  background: var(--bg-secondary);
  border-color: var(--border-strong);
}

.btn-ghost {
  background: transparent;
  color: var(--text-secondary);
  border-color: transparent;
}

.btn-ghost:hover {
  background: var(--bg-secondary);
  color: var(--text-primary);
}

.btn-accent {
  background: var(--accent-500);
  color: white;
  border-color: var(--accent-500);
}

.btn-accent:hover {
  background: var(--accent-600);
  border-color: var(--accent-600);
  color: white;
}

.btn-sm {
  padding: 6px 12px;
  font-size: 0.8125rem;
}

.btn-lg {
  padding: 14px 24px;
  font-size: 1rem;
}

/* Cards */
.card {
  background: var(--bg-primary);
  border: 1px solid var(--border-primary);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-card);
  transition: box-shadow var(--transition-fast);
}

.card:hover {
  box-shadow: var(--shadow-md);
}

.card-header {
  padding: var(--space-4) var(--space-6);
  border-bottom: 1px solid var(--border-secondary);
}

.card-body {
  padding: var(--space-6);
}

.card-footer {
  padding: var(--space-4) var(--space-6);
  border-top: 1px solid var(--border-secondary);
}

/* Inputs */
.input {
  width: 100%;
  padding: 10px 14px;
  font-size: 0.875rem;
  line-height: 1.5;
  color: var(--text-primary);
  background: var(--bg-primary);
  border: 1px solid var(--border-primary);
  border-radius: var(--radius-sm);
  transition: border-color var(--transition-fast), box-shadow var(--transition-fast);
}

.input:focus {
  outline: none;
  border-color: var(--accent-500);
  box-shadow: 0 0 0 3px var(--accent-100);
}

.input::placeholder {
  color: var(--text-muted);
}

/* Badges */
.badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-weight: 500;
  border-radius: var(--radius-full);
  white-space: nowrap;
}

.badge-neutral {
  background: var(--bg-tertiary);
  color: var(--text-secondary);
}

.badge-success {
  background: var(--success-100);
  color: var(--success-600);
}

.badge-warning {
  background: var(--warning-100);
  color: var(--warning-600);
}

.badge-error {
  background: var(--error-100);
  color: var(--error-600);
}

.badge-accent {
  background: var(--accent-100);
  color: var(--accent-600);
}

.badge-gold {
  background: var(--gold-100);
  color: var(--gold-600);
}

/* Navigation */
.nav-link {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: 8px 12px;
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--text-secondary);
  border-radius: var(--radius-sm);
  transition: all var(--transition-fast);
}

.nav-link:hover {
  background: var(--bg-secondary);
  color: var(--text-primary);
}

.nav-link.active {
  background: var(--accent-50);
  color: var(--accent-600);
}

/* Tables */
.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.875rem;
}

.table th {
  text-align: left;
  padding: 12px 16px;
  font-weight: 500;
  color: var(--text-tertiary);
  text-transform: uppercase;
  font-size: 0.6875rem;
  letter-spacing: 0.05em;
  border-bottom: 1px solid var(--border-primary);
  background: var(--bg-secondary);
}

.table td {
  padding: 14px 16px;
  border-bottom: 1px solid var(--border-secondary);
  color: var(--text-secondary);
}

.table tr:hover td {
  background: var(--bg-secondary);
}

/* Status Indicators */
.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  display: inline-block;
}

.status-dot.success { background: var(--success-500); }
.status-dot.warning { background: var(--warning-500); }
.status-dot.error { background: var(--error-500); }
.status-dot.neutral { background: var(--navy-400); }

.status-pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 10px;
  font-size: 0.75rem;
  font-weight: 500;
  border-radius: var(--radius-full);
}

/* Dividers */
.divider {
  height: 1px;
  background: var(--border-primary);
  margin: var(--space-4) 0;
}

/* ========================================
   Utilities
   ======================================== */

.text-primary { color: var(--text-primary); }
.text-secondary { color: var(--text-secondary); }
.text-tertiary { color: var(--text-tertiary); }
.text-muted { color: var(--text-muted); }
.text-accent { color: var(--accent-600); }
.text-success { color: var(--success-600); }
.text-error { color: var(--error-600); }

.font-medium { font-weight: 500; }
.font-semibold { font-weight: 600; }
.font-bold { font-weight: 700; }

.text-sm { font-size: 0.875rem; }
.text-xs { font-size: 0.75rem; }
.text-lg { font-size: 1.125rem; }
.text-xl { font-size: 1.25rem; }

.text-center { text-align: center; }
.text-right { text-align: right; }

.mb-2 { margin-bottom: var(--space-2); }
.mb-3 { margin-bottom: var(--space-3); }
.mb-4 { margin-bottom: var(--space-4); }
.mb-6 { margin-bottom: var(--space-6); }
.mb-8 { margin-bottom: var(--space-8); }

.mt-2 { margin-top: var(--space-2); }
.mt-3 { margin-top: var(--space-3); }
.mt-4 { margin-top: var(--space-4); }
.mt-6 { margin-top: var(--space-6); }

.p-4 { padding: var(--space-4); }
.p-6 { padding: var(--space-6); }
.p-8 { padding: var(--space-8); }

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

- [ ] **Step 2: Verify styles load correctly**

Open browser dev tools on any page and verify:
1. CSS variables are defined
2. Fonts load correctly (Inter, Plus Jakarta Sans)
3. Colors render as expected
4. Buttons and components have proper styling

---

## Task 2: Transform auth.html - Premium SaaS Onboarding

**Files:**
- Modify: `auth.html` (complete rewrite)

- [ ] **Step 1: Create new auth.html with premium onboarding flow**

The new auth.html should have:
1. Clean, light-themed role selection
2. Split-screen layout
3. Professional trust indicators
4. Modern form styling

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Get Started — Lawyer Sathi</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css" />
  <style>
    /* Auth Layout - Split Screen */
    .auth-page {
      display: grid;
      grid-template-columns: 1fr 1fr;
      min-height: 100vh;
    }
    
    /* Left Panel - Visual/Brand */
    .auth-left {
      background: linear-gradient(165deg, var(--navy-900) 0%, var(--navy-800) 50%, var(--navy-700) 100%);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 48px 64px;
      color: white;
      position: relative;
      overflow: hidden;
    }
    
    .auth-left::before {
      content: '';
      position: absolute;
      top: -50%;
      right: -50%;
      width: 100%;
      height: 100%;
      background: radial-gradient(circle, rgba(59, 130, 246, 0.15) 0%, transparent 70%);
      pointer-events: none;
    }
    
    .auth-brand {
      display: flex;
      align-items: center;
      gap: 12px;
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 1.25rem;
      z-index: 1;
    }
    
    .auth-brand-mark {
      width: 40px;
      height: 40px;
      background: var(--gold-500);
      border-radius: 10px;
      display: grid;
      place-items: center;
      color: var(--navy-900);
    }
    
    .auth-testimonial {
      z-index: 1;
      max-width: 400px;
    }
    
    .auth-testimonial blockquote {
      font-size: 1.25rem;
      line-height: 1.6;
      font-weight: 500;
      margin-bottom: 24px;
      color: rgba(255,255,255,0.95);
    }
    
    .auth-testimonial-author {
      display: flex;
      align-items: center;
      gap: 14px;
    }
    
    .auth-testimonial-avatar {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--accent-400), var(--accent-600));
      display: grid;
      place-items: center;
      font-weight: 600;
      font-size: 1rem;
    }
    
    .auth-testimonial-info strong {
      display: block;
      font-weight: 600;
      color: white;
    }
    
    .auth-testimonial-info span {
      font-size: 0.875rem;
      color: rgba(255,255,255,0.6);
    }
    
    .auth-stats {
      display: flex;
      gap: 32px;
      z-index: 1;
    }
    
    .auth-stat strong {
      display: block;
      font-size: 2rem;
      font-weight: 700;
      color: var(--gold-400);
    }
    
    .auth-stat span {
      font-size: 0.875rem;
      color: rgba(255,255,255,0.6);
    }
    
    /* Right Panel - Forms */
    .auth-right {
      background: var(--bg-primary);
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 48px 64px;
    }
    
    .auth-header {
      margin-bottom: 32px;
    }
    
    .auth-header h1 {
      font-size: 1.75rem;
      margin-bottom: 8px;
    }
    
    .auth-header p {
      color: var(--text-secondary);
    }
    
    /* Role Selection Cards */
    .role-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      margin-bottom: 32px;
    }
    
    .role-card {
      background: var(--bg-primary);
      border: 2px solid var(--border-primary);
      border-radius: var(--radius-lg);
      padding: 28px 24px;
      cursor: pointer;
      transition: all var(--transition-fast);
      text-align: center;
    }
    
    .role-card:hover {
      border-color: var(--accent-300);
      box-shadow: var(--shadow-md);
    }
    
    .role-card.active {
      border-color: var(--accent-500);
      background: var(--accent-50);
    }
    
    .role-icon {
      width: 56px;
      height: 56px;
      border-radius: var(--radius-md);
      display: grid;
      place-items: center;
      margin: 0 auto 16px;
      font-size: 1.5rem;
    }
    
    .role-card[data-role="user"] .role-icon {
      background: var(--accent-100);
      color: var(--accent-600);
    }
    
    .role-card[data-role="lawyer"] .role-icon {
      background: var(--gold-100);
      color: var(--gold-600);
    }
    
    .role-card h3 {
      font-size: 1rem;
      margin-bottom: 6px;
    }
    
    .role-card p {
      font-size: 0.8125rem;
      color: var(--text-tertiary);
      margin: 0;
    }
    
    /* Form Styles */
    .auth-form {
      max-width: 400px;
    }
    
    .form-group {
      margin-bottom: 20px;
    }
    
    .form-label {
      display: block;
      font-size: 0.875rem;
      font-weight: 500;
      color: var(--text-primary);
      margin-bottom: 6px;
    }
    
    .form-input {
      width: 100%;
      padding: 12px 16px;
      font-size: 0.9375rem;
      border: 1px solid var(--border-primary);
      border-radius: var(--radius-sm);
      transition: all var(--transition-fast);
    }
    
    .form-input:focus {
      outline: none;
      border-color: var(--accent-500);
      box-shadow: 0 0 0 3px var(--accent-100);
    }
    
    .form-hint {
      font-size: 0.8125rem;
      color: var(--text-tertiary);
      margin-top: 6px;
    }
    
    .btn-full {
      width: 100%;
    }
    
    .auth-divider {
      display: flex;
      align-items: center;
      gap: 16px;
      margin: 24px 0;
      color: var(--text-tertiary);
      font-size: 0.875rem;
    }
    
    .auth-divider::before,
    .auth-divider::after {
      content: '';
      flex: 1;
      height: 1px;
      background: var(--border-primary);
    }
    
    .auth-footer {
      text-align: center;
      margin-top: 24px;
      font-size: 0.875rem;
      color: var(--text-secondary);
    }
    
    .auth-footer a {
      font-weight: 500;
    }
    
    /* Trust badges */
    .trust-badges {
      display: flex;
      justify-content: center;
      gap: 24px;
      margin-top: 32px;
      padding-top: 32px;
      border-top: 1px solid var(--border-secondary);
    }
    
    .trust-badge {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.8125rem;
      color: var(--text-tertiary);
    }
    
    /* Responsive */
    @media (max-width: 1024px) {
      .auth-page {
        grid-template-columns: 1fr;
      }
      
      .auth-left {
        display: none;
      }
      
      .auth-right {
        padding: 32px 24px;
      }
    }
    
    @media (max-width: 480px) {
      .role-grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <div class="auth-page">
    <!-- Left Panel: Visual/Brand -->
    <div class="auth-left">
      <div class="auth-brand">
        <div class="auth-brand-mark">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
          </svg>
        </div>
        Lawyer Sathi
      </div>
      
      <div class="auth-testimonial">
        <blockquote>
          "Having instant access to verified lawyers during my property dispute saved me weeks of stress and uncertainty. The peace of mind is invaluable."
        </blockquote>
        <div class="auth-testimonial-author">
          <div class="auth-testimonial-avatar">RK</div>
          <div class="auth-testimonial-info">
            <strong>Rajesh Kumar</strong>
            <span>Business Owner, Mumbai</span>
          </div>
        </div>
      </div>
      
      <div class="auth-stats">
        <div class="auth-stat">
          <strong>50,000+</strong>
          <span>Cases Resolved</span>
        </div>
        <div class="auth-stat">
          <strong>2,500+</strong>
          <span>Verified Lawyers</span>
        </div>
        <div class="auth-stat">
          <strong>4.9/5</strong>
          <span>User Rating</span>
        </div>
      </div>
    </div>
    
    <!-- Right Panel: Forms -->
    <div class="auth-right">
      <div class="auth-header">
        <h1>Get Started</h1>
        <p>Choose how you'd like to use Lawyer Sathi</p>
      </div>
      
      <!-- Role Selection -->
      <div class="role-grid">
        <div class="role-card active" data-role="user" onclick="selectRole('user')">
          <div class="role-icon">
            <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/>
              <circle cx="12" cy="7" r="4"/>
            </svg>
          </div>
          <h3>I Need Legal Help</h3>
          <p>Connect with lawyers and get instant legal assistance</p>
        </div>
        
        <div class="role-card" data-role="lawyer" onclick="selectRole('lawyer')">
          <div class="role-icon">
            <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
              <path d="m9 12 2 2 4-4"/>
            </svg>
          </div>
          <h3>I'm a Lawyer</h3>
          <p>Join our network and help clients with legal matters</p>
        </div>
      </div>
      
      <!-- Auth Form -->
      <form class="auth-form" id="authForm">
        <div class="form-group">
          <label class="form-label" for="email">Email address</label>
          <input type="email" id="email" class="form-input" placeholder="you@example.com" required>
        </div>
        
        <div class="form-group">
          <label class="form-label" for="password">Password</label>
          <input type="password" id="password" class="form-input" placeholder="••••••••" required>
          <p class="form-hint">Must be at least 8 characters</p>
        </div>
        
        <button type="submit" class="btn btn-primary btn-lg btn-full">
          Continue
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M5 12h14M12 5l7 7-7 7"/>
          </svg>
        </button>
      </form>
      
      <div class="auth-divider">or</div>
      
      <button class="btn btn-secondary btn-lg btn-full" onclick="handleGoogleAuth()">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
          <path d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/>
          <path d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z" fill="#34A853"/>
          <path d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z" fill="#FBBC05"/>
          <path d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z" fill="#EA4335"/>
        </svg>
        Continue with Google
      </button>
      
      <div class="auth-footer">
        Already have an account? <a href="#" onclick="toggleAuthMode()">Sign in</a>
      </div>
      
      <!-- Trust badges -->
      <div class="trust-badges">
        <div class="trust-badge">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
          </svg>
          Bank-grade Security
        </div>
        <div class="trust-badge">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="3" y="11" width="18" height="11" rx="2" ry="2"/>
            <path d="M7 11V7a5 5 0 0 1 10 0v4"/>
          </svg>
          Verified Lawyers
        </div>
        <div class="trust-badge">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="10"/>
            <path d="M12 6v6l4 2"/>
          </svg>
          24/7 Support
        </div>
      </div>
    </div>
  </div>
  
  <script>
    // State
    let selectedRole = 'user';
    let isSignUp = true;
    
    // Role selection
    function selectRole(role) {
      selectedRole = role;
      document.querySelectorAll('.role-card').forEach(card => {
        card.classList.remove('active');
      });
      document.querySelector(`[data-role="${role}"]`).classList.add('active');
    }
    
    // Form submission
    document.getElementById('authForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const email = document.getElementById('email').value;
      const password = document.getElementById('password').value;
      
      // Store role and redirect
      localStorage.setItem('userRole', selectedRole);
      
      if (selectedRole === 'user') {
        window.location.href = 'user-dashboard.html';
      } else {
        window.location.href = 'lawyer-dashboard.html';
      }
    });
    
    // Toggle sign in/up mode
    function toggleAuthMode() {
      isSignUp = !isSignUp;
      document.querySelector('.auth-header h1').textContent = isSignUp ? 'Get Started' : 'Welcome Back';
      document.querySelector('.auth-header p').textContent = isSignUp 
        ? 'Choose how you\'d like to use Lawyer Sathi' 
        : 'Sign in to your account';
      document.querySelector('.auth-footer').innerHTML = isSignUp 
        ? 'Already have an account? <a href="#" onclick="toggleAuthMode()">Sign in</a>'
        : 'Don\'t have an account? <a href="#" onclick="toggleAuthMode()">Get started</a>';
    }
    
    // Google auth handler
    function handleGoogleAuth() {
      localStorage.setItem('userRole', selectedRole);
      if (selectedRole === 'user') {
        window.location.href = 'user-dashboard.html';
      } else {
        window.location.href = 'lawyer-dashboard.html';
      }
    }
  </script>
</body>
</html>
```

---

## Task 3: Create New index.html Landing Page

**Files:**
- Modify: `index.html` (complete rewrite)

- [ ] **Step 1: Write landing page with real SaaS structure**

Key sections needed:
1. Clean navbar with logo, nav links, CTA
2. Hero with clear value prop, NOT floating phones
3. Feature grid with real content
4. How it works section
5. Trust indicators / testimonials
6. Pricing preview
7. CTA section
8. Professional footer

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Lawyer Sathi — Legal Protection in Under 30 Seconds</title>
  <meta name="description" content="Connect with verified lawyers instantly. 24/7 legal protection for individuals and businesses." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css" />
  <style>
    /* Navigation */
    .navbar {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      z-index: 100;
      background: rgba(255, 255, 255, 0.95);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border-secondary);
    }
    
    .navbar-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 72px;
    }
    
    .nav-brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 1.25rem;
      color: var(--text-primary);
    }
    
    .nav-brand-mark {
      width: 36px;
      height: 36px;
      background: var(--navy-900);
      border-radius: 8px;
      display: grid;
      place-items: center;
      color: var(--gold-400);
    }
    
    .nav-links {
      display: flex;
      gap: 8px;
    }
    
    .nav-link {
      padding: 8px 14px;
      font-size: 0.9375rem;
      font-weight: 500;
      color: var(--text-secondary);
      border-radius: var(--radius-sm);
      transition: all var(--transition-fast);
    }
    
    .nav-link:hover {
      color: var(--text-primary);
      background: var(--bg-secondary);
    }
    
    .nav-cta {
      display: flex;
      gap: 12px;
    }
    
    /* Hero */
    .hero {
      padding: 140px 0 100px;
      background: linear-gradient(180deg, var(--bg-primary) 0%, var(--bg-secondary) 100%);
      position: relative;
      overflow: hidden;
    }
    
    .hero::before {
      content: '';
      position: absolute;
      top: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 1200px;
      height: 600px;
      background: radial-gradient(ellipse at center, rgba(59, 130, 246, 0.08) 0%, transparent 70%);
      pointer-events: none;
    }
    
    .hero-content {
      text-align: center;
      max-width: 800px;
      margin: 0 auto;
      position: relative;
      z-index: 1;
    }
    
    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 16px;
      background: var(--accent-50);
      border: 1px solid var(--accent-200);
      border-radius: var(--radius-full);
      font-size: 0.875rem;
      font-weight: 500;
      color: var(--accent-600);
      margin-bottom: 24px;
    }
    
    .hero-badge::before {
      content: '';
      width: 8px;
      height: 8px;
      background: var(--success-500);
      border-radius: 50%;
      animation: pulse 2s infinite;
    }
    
    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.5; }
    }
    
    .hero h1 {
      font-size: 3.5rem;
      line-height: 1.1;
      margin-bottom: 20px;
    }
    
    .hero h1 span {
      background: linear-gradient(135deg, var(--accent-600), var(--accent-400));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
    
    .hero p {
      font-size: 1.25rem;
      color: var(--text-secondary);
      max-width: 600px;
      margin: 0 auto 32px;
    }
    
    .hero-cta {
      display: flex;
      gap: 16px;
      justify-content: center;
      margin-bottom: 48px;
    }
    
    .hero-stats {
      display: flex;
      justify-content: center;
      gap: 48px;
    }
    
    .hero-stat {
      text-align: center;
    }
    
    .hero-stat strong {
      display: block;
      font-size: 2rem;
      font-weight: 700;
      color: var(--text-primary);
    }
    
    .hero-stat span {
      font-size: 0.875rem;
      color: var(--text-tertiary);
    }
    
    /* Dashboard Preview */
    .dashboard-preview {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 24px;
      position: relative;
      z-index: 1;
    }
    
    .dashboard-frame {
      background: var(--bg-primary);
      border: 1px solid var(--border-primary);
      border-radius: var(--radius-xl);
      box-shadow: var(--shadow-elevated);
      overflow: hidden;
    }
    
    .dashboard-header {
      display: flex;
      align-items: center;
      gap: 16px;
      padding: 12px 16px;
      background: var(--bg-secondary);
      border-bottom: 1px solid var(--border-secondary);
    }
    
    .window-controls {
      display: flex;
      gap: 8px;
    }
    
    .window-control {
      width: 12px;
      height: 12px;
      border-radius: 50%;
    }
    
    .window-control.red { background: #ef4444; }
    .window-control.yellow { background: #f59e0b; }
    .window-control.green { background: #10b981; }
    
    .dashboard-address {
      flex: 1;
      text-align: center;
      font-size: 0.8125rem;
      color: var(--text-tertiary);
      background: var(--bg-primary);
      padding: 6px 16px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-primary);
    }
    
    .dashboard-content {
      display: grid;
      grid-template-columns: 220px 1fr 280px;
      height: 500px;
    }
    
    .dashboard-sidebar {
      background: var(--bg-secondary);
      border-right: 1px solid var(--border-secondary);
      padding: 20px 16px;
    }
    
    .sidebar-item {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 8px 12px;
      font-size: 0.875rem;
      color: var(--text-secondary);
      border-radius: var(--radius-sm);
      margin-bottom: 4px;
    }
    
    .sidebar-item.active {
      background: var(--bg-primary);
      color: var(--accent-600);
      font-weight: 500;
    }
    
    .dashboard-main {
      padding: 24px;
      overflow: auto;
    }
    
    .dashboard-rail {
      background: var(--bg-secondary);
      border-left: 1px solid var(--border-secondary);
      padding: 20px;
    }
    
    /* Features */
    .features {
      padding: 100px 0;
      background: var(--bg-primary);
    }
    
    .section-header {
      text-align: center;
      max-width: 600px;
      margin: 0 auto 64px;
    }
    
    .section-header h2 {
      font-size: 2.5rem;
      margin-bottom: 16px;
    }
    
    .section-header p {
      font-size: 1.125rem;
      color: var(--text-secondary);
    }
    
    .feature-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
    }
    
    .feature-card {
      padding: 32px;
      background: var(--bg-secondary);
      border: 1px solid var(--border-secondary);
      border-radius: var(--radius-lg);
      transition: all var(--transition-fast);
    }
    
    .feature-card:hover {
      box-shadow: var(--shadow-md);
      transform: translateY(-2px);
    }
    
    .feature-icon {
      width: 48px;
      height: 48px;
      border-radius: var(--radius-md);
      display: grid;
      place-items: center;
      margin-bottom: 20px;
      font-size: 1.25rem;
    }
    
    .feature-icon.blue {
      background: var(--accent-100);
      color: var(--accent-600);
    }
    
    .feature-icon.gold {
      background: var(--gold-100);
      color: var(--gold-600);
    }
    
    .feature-icon.green {
      background: var(--success-100);
      color: var(--success-600);
    }
    
    .feature-card h3 {
      font-size: 1.125rem;
      margin-bottom: 8px;
    }
    
    .feature-card p {
      font-size: 0.9375rem;
      color: var(--text-secondary);
      margin: 0;
    }
    
    /* How it works */
    .how-it-works {
      padding: 100px 0;
      background: var(--bg-secondary);
    }
    
    .steps {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 32px;
    }
    
    .step {
      text-align: center;
    }
    
    .step-number {
      width: 48px;
      height: 48px;
      background: var(--navy-900);
      color: white;
      border-radius: 50%;
      display: grid;
      place-items: center;
      font-weight: 700;
      margin: 0 auto 20px;
    }
    
    .step h3 {
      font-size: 1.125rem;
      margin-bottom: 8px;
    }
    
    .step p {
      font-size: 0.9375rem;
      color: var(--text-secondary);
      margin: 0;
    }
    
    /* Testimonials */
    .testimonials {
      padding: 100px 0;
      background: var(--bg-primary);
    }
    
    .testimonial-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
    }
    
    .testimonial-card {
      padding: 32px;
      background: var(--bg-secondary);
      border: 1px solid var(--border-secondary);
      border-radius: var(--radius-lg);
    }
    
    .testimonial-card blockquote {
      font-size: 1rem;
      line-height: 1.6;
      color: var(--text-primary);
      margin: 0 0 20px;
    }
    
    .testimonial-author {
      display: flex;
      align-items: center;
      gap: 12px;
    }
    
    .testimonial-avatar {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--accent-400), var(--accent-600));
      display: grid;
      place-items: center;
      color: white;
      font-weight: 600;
    }
    
    .testimonial-info strong {
      display: block;
      font-weight: 600;
      color: var(--text-primary);
    }
    
    .testimonial-info span {
      font-size: 0.875rem;
      color: var(--text-tertiary);
    }
    
    /* CTA Section */
    .cta-section {
      padding: 100px 0;
      background: var(--navy-900);
      text-align: center;
    }
    
    .cta-section h2 {
      color: white;
      font-size: 2.5rem;
      margin-bottom: 16px;
    }
    
    .cta-section p {
      color: var(--navy-300);
      font-size: 1.125rem;
      max-width: 500px;
      margin: 0 auto 32px;
    }
    
    /* Footer */
    .footer {
      padding: 64px 0 32px;
      background: var(--bg-secondary);
      border-top: 1px solid var(--border-primary);
    }
    
    .footer-grid {
      display: grid;
      grid-template-columns: 2fr repeat(3, 1fr);
      gap: 48px;
      margin-bottom: 48px;
    }
    
    .footer-brand {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 1.25rem;
      margin-bottom: 12px;
    }
    
    .footer-desc {
      font-size: 0.9375rem;
      color: var(--text-secondary);
      max-width: 280px;
    }
    
    .footer-links h4 {
      font-size: 0.875rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      margin-bottom: 16px;
    }
    
    .footer-links a {
      display: block;
      font-size: 0.9375rem;
      color: var(--text-secondary);
      margin-bottom: 8px;
      transition: color var(--transition-fast);
    }
    
    .footer-links a:hover {
      color: var(--text-primary);
    }
    
    .footer-bottom {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-top: 32px;
      border-top: 1px solid var(--border-primary);
    }
    
    .footer-copyright {
      font-size: 0.875rem;
      color: var(--text-tertiary);
    }
    
    .footer-legal {
      display: flex;
      gap: 24px;
    }
    
    .footer-legal a {
      font-size: 0.875rem;
      color: var(--text-secondary);
    }
    
    /* Responsive */
    @media (max-width: 1024px) {
      .feature-grid,
      .testimonial-grid {
        grid-template-columns: repeat(2, 1fr);
      }
      
      .steps {
        grid-template-columns: repeat(2, 1fr);
      }
      
      .dashboard-content {
        grid-template-columns: 1fr;
      }
      
      .dashboard-sidebar,
      .dashboard-rail {
        display: none;
      }
    }
    
    @media (max-width: 768px) {
      .hero h1 {
        font-size: 2.5rem;
      }
      
      .nav-links {
        display: none;
      }
      
      .feature-grid,
      .testimonial-grid {
        grid-template-columns: 1fr;
      }
      
      .steps {
        grid-template-columns: 1fr;
      }
      
      .footer-grid {
        grid-template-columns: 1fr 1fr;
      }
      
      .hero-stats {
        flex-direction: column;
        gap: 24px;
      }
    }
  </style>
</head>
<body>
  <!-- Navigation -->
  <nav class="navbar">
    <div class="container navbar-inner">
      <a href="/" class="nav-brand">
        <div class="nav-brand-mark">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
          </svg>
        </div>
        Lawyer Sathi
      </a>
      
      <div class="nav-links">
        <a href="#features" class="nav-link">Features</a>
        <a href="#how-it-works" class="nav-link">How it Works</a>
        <a href="#testimonials" class="nav-link">Testimonials</a>
        <a href="#pricing" class="nav-link">Pricing</a>
      </div>
      
      <div class="nav-cta">
        <a href="auth.html" class="btn btn-ghost">Sign In</a>
        <a href="auth.html" class="btn btn-primary">Get Started</a>
      </div>
    </div>
  </nav>

  <!-- Hero -->
  <section class="hero">
    <div class="container">
      <div class="hero-content">
        <div class="hero-badge">Now serving 2,500+ lawyers across India</div>
        <h1>Legal Protection in <span>Under 30 Seconds</span></h1>
        <p>Connect with verified lawyers instantly. Emergency SOS, video consultations, and case management—all in one secure platform.</p>
        <div class="hero-cta">
          <a href="auth.html" class="btn btn-primary btn-lg">
            Get Started Free
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M5 12h14M12 5l7 7-7 7"/>
            </svg>
          </a>
          <a href="#how-it-works" class="btn btn-secondary btn-lg">See How It Works</a>
        </div>
        <div class="hero-stats">
          <div class="hero-stat">
            <strong>50,000+</strong>
            <span>Cases Resolved</span>
          </div>
          <div class="hero-stat">
            <strong>2,500+</strong>
            <span>Verified Lawyers</span>
          </div>
          <div class="hero-stat">
            <strong>4.9/5</strong>
            <span>User Rating</span>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Dashboard Preview -->
    <div class="dashboard-preview">
      <div class="dashboard-frame">
        <div class="dashboard-header">
          <div class="window-controls">
            <span class="window-control red"></span>
            <span class="window-control yellow"></span>
            <span class="window-control green"></span>
          </div>
          <div class="dashboard-address">app.lawyersathi.com/dashboard</div>
        </div>
        <div class="dashboard-content">
          <div class="dashboard-sidebar">
            <div class="sidebar-item active">Dashboard</div>
            <div class="sidebar-item">SOS Center</div>
            <div class="sidebar-item">Find Lawyers</div>
            <div class="sidebar-item">Messages</div>
            <div class="sidebar-item">Evidence Vault</div>
            <div class="sidebar-item">Documents</div>
            <div class="sidebar-item">Settings</div>
          </div>
          <div class="dashboard-main">
            <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-bottom: 24px;">
              <div style="padding: 20px; background: var(--bg-secondary); border-radius: var(--radius-md); border: 1px solid var(--border-secondary);">
                <div style="font-size: 0.875rem; color: var(--text-tertiary); margin-bottom: 8px;">Protection Status</div>
                <div style="display: flex; align-items: center; gap: 8px; color: var(--success-600); font-weight: 600;">
                  <span style="width: 8px; height: 8px; background: var(--success-500); border-radius: 50%;"></span>
                  Active
                </div>
              </div>
              <div style="padding: 20px; background: var(--bg-secondary); border-radius: var(--radius-md); border: 1px solid var(--border-secondary);">
                <div style="font-size: 0.875rem; color: var(--text-tertiary); margin-bottom: 8px;">Available Lawyers</div>
                <div style="font-size: 1.25rem; font-weight: 700;">247</div>
              </div>
              <div style="padding: 20px; background: var(--bg-secondary); border-radius: var(--radius-md); border: 1px solid var(--border-secondary);">
                <div style="font-size: 0.875rem; color: var(--text-tertiary); margin-bottom: 8px;">Response Time</div>
                <div style="font-size: 1.25rem; font-weight: 700;">&lt;30s</div>
              </div>
            </div>
            <div style="padding: 24px; background: var(--bg-secondary); border-radius: var(--radius-md); border: 1px solid var(--border-secondary);">
              <div style="font-weight: 600; margin-bottom: 16px;">Active Cases</div>
              <div style="display: flex; flex-direction: column; gap: 12px;">
                <div style="display: flex; justify-content: space-between; align-items: center; padding: 12px; background: white; border-radius: var(--radius-sm);">
                  <div style="display: flex; align-items: center; gap: 12px;">
                    <div style="width: 36px; height: 36px; background: var(--accent-100); border-radius: var(--radius-sm); display: grid; place-items: center; color: var(--accent-600);">P</div>
                    <div>
                      <div style="font-weight: 500;">Property Dispute</div>
                      <div style="font-size: 0.8125rem; color: var(--text-tertiary);">Adv. Sharma assigned</div>
                    </div>
                  </div>
                  <span class="badge badge-success">In Progress</span>
                </div>
                <div style="display: flex; justify-content: space-between; align-items: center; padding: 12px; background: white; border-radius: var(--radius-sm);">
                  <div style="display: flex; align-items: center; gap: 12px;">
                    <div style="width: 36px; height: 36px; background: var(--gold-100); border-radius: var(--radius-sm); display: grid; place-items: center; color: var(--gold-600);">C</div>
                    <div>
                      <div style="font-weight: 500;">Contract Review</div>
                      <div style="font-size: 0.8125rem; color: var(--text-tertiary);">Awaiting documents</div>
                    </div>
                  </div>
                  <span class="badge badge-warning">Pending</span>
                </div>
              </div>
            </div>
          </div>
          <div class="dashboard-rail">
            <div style="font-weight: 600; margin-bottom: 16px;">Online Lawyers</div>
            <div style="display: flex; flex-direction: column; gap: 12px;">
              <div style="display: flex; align-items: center; gap: 10px;">
                <div style="width: 32px; height: 32px; background: linear-gradient(135deg, #4f46e5, #7c3aed); border-radius: 50%; display: grid; place-items: center; color: white; font-size: 0.75rem; font-weight: 600;">AS</div>
                <div>
                  <div style="font-size: 0.875rem; font-weight: 500;">Adv. Sharma</div>
                  <div style="font-size: 0.75rem; color: var(--success-600);">● Available</div>
                </div>
              </div>
              <div style="display: flex; align-items: center; gap: 10px;">
                <div style="width: 32px; height: 32px; background: linear-gradient(135deg, #0891b2, #06b6d4); border-radius: 50%; display: grid; place-items: center; color: white; font-size: 0.75rem; font-weight: 600;">PK</div>
                <div>
                  <div style="font-size: 0.875rem; font-weight: 500;">Adv. Kumar</div>
                  <div style="font-size: 0.75rem; color: var(--success-600);">● Available</div>
                </div>
              </div>
              <div style="display: flex; align-items: center; gap: 10px;">
                <div style="width: 32px; height: 32px; background: linear-gradient(135deg, #dc2626, #f87171); border-radius: 50%; display: grid; place-items: center; color: white; font-size: 0.75rem; font-weight: 600;">SP</div>
                <div>
                  <div style="font-size: 0.875rem; font-weight: 500;">Adv. Patel</div>
                  <div style="font-size: 0.75rem; color: var(--text-tertiary);">○ Busy</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Features -->
  <section class="features" id="features">
    <div class="container">
      <div class="section-header">
        <h2>Everything You Need for Legal Protection</h2>
        <p>From emergency situations to ongoing case management, Lawyer Sathi provides complete legal coverage.</p>
      </div>
      
      <div class="feature-grid">
        <div class="feature-card">
          <div class="feature-icon blue">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="12" cy="12" r="10"/>
              <path d="m9 12 2 2 4-4"/>
            </svg>
          </div>
          <h3>Emergency SOS</h3>
          <p>Instant connection to available lawyers in critical situations. 24/7 protection when you need it most.</p>
        </div>
        
        <div class="feature-card">
          <div class="feature-icon gold">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/>
              <circle cx="9" cy="7" r="4"/>
              <path d="M23 21v-2a4 4 0 0 0-3-3.87"/>
              <path d="M16 3.13a4 4 0 0 1 0 7.75"/>
            </svg>
          </div>
          <h3>Verified Lawyers</h3>
          <p>All lawyers are thoroughly vetted with verified credentials, ratings, and client reviews.</p>
        </div>
        
        <div class="feature-card">
          <div class="feature-icon green">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M23 7l-7 5-7-5-9 5 9 5 7-5 7 5 9-5z"/>
              <path d="M12 22v-6"/>
            </svg>
          </div>
          <h3>Video Consultations</h3>
          <p>Face-to-face consultations with lawyers from anywhere. Secure, encrypted video calls.</p>
        </div>
        
        <div class="feature-card">
          <div class="feature-icon blue">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
              <polyline points="14 2 14 8 20 8"/>
              <line x1="16" y1="13" x2="8" y2="13"/>
              <line x1="16" y1="17" x2="8" y2="17"/>
              <polyline points="10 9 9 9 8 9"/>
            </svg>
          </div>
          <h3>Evidence Vault</h3>
          <p>Secure document storage with tamper-proof timestamping. Organize case files with ease.</p>
        </div>
        
        <div class="feature-card">
          <div class="feature-icon gold">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="12" cy="12" r="10"/>
              <polyline points="12 6 12 12 16 14"/>
            </svg>
          </div>
          <h3>Real-Time Tracking</h3>
          <p>Track case progress, upcoming hearings, and lawyer responses all in one dashboard.</p>
        </div>
        
        <div class="feature-card">
          <div class="feature-icon green">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="3" y="11" width="18" height="11" rx="2" ry="2"/>
              <path d="M7 11V7a5 5 0 0 1 10 0v4"/>
            </svg>
          </div>
          <h3>Bank-Grade Security</h3>
          <p>End-to-end encryption, secure data storage, and strict privacy compliance.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- How It Works -->
  <section class="how-it-works" id="how-it-works">
    <div class="container">
      <div class="section-header">
        <h2>How Lawyer Sathi Works</h2>
        <p>Get legal protection in four simple steps</p>
      </div>
      
      <div class="steps">
        <div class="step">
          <div class="step-number">1</div>
          <h3>Create Account</h3>
          <p>Sign up in seconds. Choose whether you need legal help or are a lawyer.</p>
        </div>
        
        <div class="step">
          <div class="step-number">2</div>
          <h3>Describe Your Case</h3>
          <p>Share details about your legal situation or browse available lawyers.</p>
        </div>
        
        <div class="step">
          <div class="step-number">3</div>
          <h3>Connect Instantly</h3>
          <p>Get matched with verified lawyers ready to help. Emergency SOS available 24/7.</p>
        </div>
        
        <div class="step">
          <div class="step-number">4</div>
          <h3>Resolve & Protect</h3>
          <p>Work with your lawyer to resolve your case. Track progress in real-time.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Testimonials -->
  <section class="testimonials" id="testimonials">
    <div class="container">
      <div class="section-header">
        <h2>Trusted by Thousands</h2>
        <p>See what our users say about Lawyer Sathi</p>
      </div>
      
      <div class="testimonial-grid">
        <div class="testimonial-card">
          <blockquote>"During my property dispute, having instant access to a verified lawyer saved me weeks of stress. The peace of mind is invaluable."</blockquote>
          <div class="testimonial-author">
            <div class="testimonial-avatar">RK</div>
            <div class="testimonial-info">
              <strong>Rajesh Kumar</strong>
              <span>Business Owner, Mumbai</span>
            </div>
          </div>
        </div>
        
        <div class="testimonial-card">
          <blockquote>"As a lawyer, this platform has helped me connect with genuine clients. The case management tools are excellent."</blockquote>
          <div class="testimonial-author">
            <div class="testimonial-avatar">AP</div>
            <div class="testimonial-info">
              <strong>Adv. Priya Sharma</strong>
              <span>Corporate Lawyer, Delhi</span>
            </div>
          </div>
        </div>
        
        <div class="testimonial-card">
          <blockquote>"The emergency SOS feature gave me immediate legal assistance during a late-night incident. Truly life-saving."</blockquote>
          <div class="testimonial-author">
            <div class="testimonial-avatar">SM</div>
            <div class="testimonial-info">
              <strong>Sunita Mehta</strong>
              <span>Teacher, Bangalore</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- CTA Section -->
  <section class="cta-section">
    <div class="container">
      <h2>Ready for Legal Protection?</h2>
      <p>Join 50,000+ users who trust Lawyer Sathi for their legal needs.</p>
      <a href="auth.html" class="btn btn-lg" style="background: white; color: var(--navy-900);">
        Get Started Free
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M5 12h14M12 5l7 7-7 7"/>
        </svg>
      </a>
    </div>
  </section>

  <!-- Footer -->
  <footer class="footer">
    <div class="container">
      <div class="footer-grid">
        <div>
          <div class="footer-brand">Lawyer Sathi</div>
          <p class="footer-desc">India's most trusted legal-tech platform. Instant access to verified lawyers, 24/7.</p>
        </div>
        
        <div class="footer-links">
          <h4>Product</h4>
          <a href="#">Features</a>
          <a href="#">Pricing</a>
          <a href="#">For Lawyers</a>
          <a href="#">Enterprise</a>
        </div>
        
        <div class="footer-links">
          <h4>Company</h4>
          <a href="#">About</a>
          <a href="#">Careers</a>
          <a href="#">Blog</a>
          <a href="#">Contact</a>
        </div>
        
        <div class="footer-links">
          <h4>Legal</h4>
          <a href="#">Privacy</a>
          <a href="#">Terms</a>
          <a href="#">Security</a>
          <a href="#">Compliance</a>
        </div>
      </div>
      
      <div class="footer-bottom">
        <div class="footer-copyright">2024 Lawyer Sathi. All rights reserved.</div>
        <div class="footer-legal">
          <a href="#">Privacy Policy</a>
          <a href="#">Terms of Service</a>
        </div>
      </div>
    </div>
  </footer>

  <script>
    // Smooth scroll for nav links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
      anchor.addEventListener('click', function (e) {
        e.preventDefault();
        const target = document.querySelector(this.getAttribute('href'));
        if (target) {
          target.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
      });
    });
  </script>
</body>
</html>
```

---

## Task 4: Enhance user-dashboard.html

**Files:**
- Modify: `user-dashboard.html`

- [ ] **Step 1: Apply new visual system to user dashboard**

Update the dashboard to use:
- New color palette
- Clean card layouts
- Professional spacing
- Updated typography

Key changes:
1. Update CSS variables to match new design system
2. Clean up visual clutter
3. Enhance sidebar navigation
4. Improve dashboard cards and KPIs
5. Update table styles
6. Add subtle hover effects

---

## Task 5: Transform lawyer-dashboard.html

**Files:**
- Modify: `lawyer-dashboard.html`

- [ ] **Step 1: Transform to operations console style**

Make it feel like:
- Stripe dashboard
- CRM operations console
- Legal workspace

Key changes:
1. Light theme throughout
2. Clean KPI cards with real data
3. Structured tables for cases
4. Professional charts/analytics placeholders
5. Client pipeline view
6. Calendar integration placeholder
7. Earnings analytics section

---

## Task 6: Transform lawyer-sos-console.html

**Files:**
- Modify: `lawyer-sos-console.html`

- [ ] **Step 1: Transform to operational emergency dashboard**

Remove:
- Giant glowing red SOS circle
- Sci-fi alarm interface elements
- Excessive animations

Add:
- Real-time status cards
- Structured emergency workflow
- Lawyer assignment progress
- Recording status
- Evidence sync status
- Location sharing info
- Emergency contacts list
- Active timeline
- Status badges (not glowing effects)

Style it like:
- Banking fraud alert systems
- Uber emergency systems
- Enterprise monitoring dashboard

---

## Task 7: Transform admin-panel.html

**Files:**
- Modify: `admin-panel.html`

- [ ] **Step 1: Simplify to enterprise monitoring style**

Make it feel:
- Enterprise-grade
- Internal operations system
- Highly functional
- Monitoring-focused
- Less flashy, more operational

Key changes:
1. Light theme
2. Data tables for user management
3. System status indicators
4. Analytics charts
5. Clean navigation
6. Functional over decorative

---

## Testing Strategy

For each page transformation:

1. **Visual Testing:**
   - Verify layout renders correctly
   - Check responsive behavior
   - Ensure no broken styles
   - Confirm accessibility (contrast, focus states)

2. **Functional Testing:**
   - Navigation works
   - Forms submit correctly
   - Interactive elements function
   - LocalStorage operations work

3. **Cross-browser:**
   - Test in Chrome, Firefox, Safari
   - Verify mobile responsiveness

4. **Performance:**
   - Check load times
   - Verify no console errors
   - Ensure smooth animations

---

## Commit Strategy

Commit after each major file transformation:

1. `git add styles.css && git commit -m "feat: implement new design system tokens"`
2. `git add auth.html && git commit -m "feat: transform auth to premium SaaS onboarding"`
3. `git add index.html && git commit -m "feat: create new landing page with SaaS layout"`
4. `git add user-dashboard.html && git commit -m "feat: enhance user dashboard styling"`
5. `git add lawyer-dashboard.html && git commit -m "feat: transform lawyer dashboard to operations console"`
6. `git add lawyer-sos-console.html && git commit -m "feat: redesign SOS console to operational dashboard"`
7. `git add admin-panel.html && git commit -m "feat: simplify admin panel to enterprise monitoring"`

---

## Completion Criteria

- [ ] All pages use new light-themed design system
- [ ] No mobile mockups or floating phones
- [ ] No sci-fi/futuristic elements
- [ ] Professional SaaS appearance
- [ ] Clean, trustworthy visual design
- [ ] Responsive on all screen sizes
- [ ] All interactive elements functional
- [ ] No console errors
- [ ] Consistent styling across all pages
- [ ] Looks like a real legal-tech platform

---

## Plan complete and ready for execution.
