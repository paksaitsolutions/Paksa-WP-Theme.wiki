<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Paksa Theme</h1><p><strong>A production-grade, reusable WordPress theme framework built with native Gutenberg and Full Site Editing (FSE).</strong></p><p>Paksa Theme is designed to provide an <strong>Elementor-class visual website-building experience without depending on Elementor or another third-party page builder</strong>. It extends WordPress's native block editor with a comprehensive visual editing system while preserving the native WordPress architecture underneath.</p><hr><h2>🚀 What is Paksa Theme?</h2><p>Paksa Theme is more than a traditional WordPress theme. It is a reusable <strong>visual website-building framework</strong> designed for agencies, businesses, developers, and client websites.</p><p>The architecture separates:</p><ul><li><p><strong>Theme code</strong> — maintained in GitHub</p></li><li><p><strong>Design system</strong> — powered by <code inline="">theme.json</code> and WordPress Global Styles</p></li><li><p><strong>Client content</strong> — stored in the WordPress database</p></li><li><p><strong>Visual editing</strong> — powered by native Gutenberg/FSE</p></li><li><p><strong>Reusable compositions</strong> — powered by native WordPress patterns and reusable blocks</p></li><li><p><strong>Business functionality</strong> — implemented through modular WordPress components</p></li></ul><p>This allows the same theme architecture to be deployed across different websites without embedding one client's content into the theme itself.</p><hr><h2>✨ Core Capabilities</h2><h3>Visual Website Builder</h3><p>Paksa Theme extends the native Gutenberg editor with an advanced visual-building workflow.</p><p>Features include:</p><ul><li><p>Visual section building</p></li><li><p>Container-based layouts</p></li><li><p>Nested containers</p></li><li><p>Multi-column layouts</p></li><li><p>Visual layout presets</p></li><li><p>Contextual editing</p></li><li><p>Visual block targeting</p></li><li><p>Canvas overlays</p></li><li><p>Breadcrumb navigation</p></li><li><p>Visual spacing controls</p></li><li><p>Container width controls</p></li><li><p>Column resizing</p></li><li><p>Alignment controls</p></li><li><p>Responsive layout controls</p></li><li><p>Desktop / Tablet / Mobile preview</p></li><li><p>Responsive visibility</p></li><li><p>Block duplication and movement</p></li><li><p>Copy Style / Paste Style</p></li><li><p>Empty-section insertion tools</p></li><li><p>Pattern insertion</p></li><li><p>Reusable compositions</p></li></ul><p>The objective is an <strong>Elementor-class editing experience implemented through native Gutenberg APIs</strong>.</p><hr><h1>🎨 Design System</h1><p>Paksa Theme uses WordPress's native design-system architecture rather than maintaining a separate proprietary token database.</p><p>The design system is built around:</p><pre><code class="language-text">theme.json
    ↓
WordPress Global Styles
    ↓
Style Variations
    ↓
Native Block Styles
    ↓
Paksa Visual Editor
</code></pre><p>Supported design-system areas include:</p><ul><li><p>Colors</p></li><li><p>Gradients</p></li><li><p>Typography</p></li><li><p>Font families</p></li><li><p>Fluid typography</p></li><li><p>Spacing</p></li><li><p>Layout widths</p></li><li><p>Border radius</p></li><li><p>Shadows</p></li><li><p>Buttons</p></li><li><p>Cards</p></li><li><p>Forms</p></li><li><p>Motion</p></li><li><p>Responsive behavior</p></li></ul><p>The theme also provides multiple visual personalities through native WordPress style variations.</p><hr><h1>🌐 Global Styles &amp; Local Overrides</h1><p>Paksa Theme distinguishes between <strong>global design decisions</strong> and <strong>local block customizations</strong>.</p><h3>Global Styles</h3><p>Global styling is managed through the native WordPress Global Styles system.</p><p>The editor provides access to:</p><ul><li><p>Global color references</p></li><li><p>Typography scale</p></li><li><p>Layout widths</p></li><li><p>Spacing scale</p></li><li><p>Radius tokens</p></li><li><p>Shadow presets</p></li><li><p>Style variations</p></li></ul><h3>Local Overrides</h3><p>Individual blocks can override global settings when required.</p><p>Paksa Theme identifies local overrides and provides controls to:</p><pre><code class="language-text">Reset Override
Reset All to Global
</code></pre><p>Resetting an override removes only the local value and does not modify the global design system.</p><hr><h1>📐 Responsive Design</h1><p>Responsive editing is integrated directly into the visual editor.</p><p>Supported editing modes include:</p><pre><code class="language-text">Desktop
Tablet
Mobile
</code></pre><p>Responsive capabilities include:</p><ul><li><p>Column configuration</p></li><li><p>Responsive stacking</p></li><li><p>Width presets</p></li><li><p>Visibility controls</p></li><li><p>Spacing</p></li><li><p>Alignment</p></li><li><p>Layout behavior</p></li><li><p>Mobile-specific composition</p></li></ul><p>The responsive system uses actual Gutenberg block attributes and native WordPress styles rather than maintaining a separate responsive database.</p><hr><h1>🧩 Native Block Architecture</h1><p>Paksa Theme is built around the WordPress block tree.</p><p>The fundamental architecture is:</p><pre><code class="language-text">Page
│
├── Section
│   └── Container
│       ├── Heading
│       ├── Paragraph
│       └── Button
│
├── Section
│   └── Columns
│       ├── Column
│       │   ├── Image
│       │   └── Text
│       │
│       └── Column
│           ├── Heading
│           └── Button
│
└── Section
    └── Pattern
</code></pre><p>The actual Gutenberg block tree remains the <strong>single source of truth</strong>.</p><p>Paksa Theme does not maintain a second page-builder representation.</p><hr><h1>🧱 Paksa Visual Architecture</h1><p>The visual editor is organized around the existing:</p><pre><code class="language-javascript">window.paksaVisual
</code></pre><p>architecture.</p><p>Major capabilities include:</p><pre><code class="language-text">paksaVisual
│
├── CANVAS
│   ├── Selection
│   ├── Overlay
│   ├── Breadcrumbs
│   ├── Container boundaries
│   └── Visual guides
│
├── GLOBAL
│   ├── Global Styles
│   ├── Style Variations
│   ├── Override detection
│   └── Reset to Global
│
└── BUILDER
    ├── Sections
    ├── Containers
    ├── Layouts
    ├── Responsive editing
    └── Composition
</code></pre><p>Existing capabilities are extended rather than duplicated as the visual system evolves.</p><hr><h1>🧭 Navigator</h1><p>Paksa Theme includes a visual Navigator for navigating complex block structures.</p><p>It provides:</p><ul><li><p>Block hierarchy</p></li><li><p>Sections</p></li><li><p>Containers</p></li><li><p>Columns</p></li><li><p>Content blocks</p></li><li><p>Search</p></li><li><p>Selection</p></li><li><p>Expand / collapse</p></li><li><p>Contextual actions</p></li><li><p>Inline naming</p></li><li><p>Move</p></li><li><p>Duplicate</p></li><li><p>Delete</p></li></ul><p>The Navigator operates against the actual Gutenberg block tree.</p><hr><h1>🧰 Section Builder</h1><p>The Section Builder provides a visual workflow for constructing page sections.</p><p>Users can select layouts such as:</p><pre><code class="language-text">1 Column
2 Columns
3 Columns
4 Columns
50 / 50
60 / 40
40 / 60
Content + Sidebar
</code></pre><p>It also provides access to registered WordPress patterns and page starters.</p><p>Patterns are inserted using native WordPress block APIs.</p><hr><h1>🧩 Pattern Library</h1><p>Paksa Theme provides a reusable pattern architecture for common website sections.</p><p>Pattern categories include areas such as:</p><ul><li><p>Hero</p></li><li><p>Content</p></li><li><p>Features</p></li><li><p>Services</p></li><li><p>Products</p></li><li><p>Testimonials</p></li><li><p>Pricing</p></li><li><p>CTA</p></li><li><p>Contact</p></li><li><p>FAQ</p></li><li><p>Blog</p></li><li><p>Footer</p></li><li><p>Layouts</p></li></ul><p>The pattern system uses the WordPress pattern registry rather than a proprietary pattern database.</p><hr><h1>🔄 Reusable Patterns</h1><p>Sections and compositions can be saved using WordPress's native reusable-pattern infrastructure.</p><p>This allows teams to create reusable components that can be inserted across pages.</p><p>The architecture uses:</p><pre><code class="language-text">wp_block
</code></pre><p>and native WordPress APIs.</p><p>No custom Paksa reusable-content database is required.</p><hr><h1>🎛️ Contextual Editing</h1><p>Paksa Theme adds contextual controls around selected blocks.</p><p>Depending on the selected block, users can access controls for:</p><ul><li><p>Layout</p></li><li><p>Spacing</p></li><li><p>Alignment</p></li><li><p>Typography</p></li><li><p>Color</p></li><li><p>Background</p></li><li><p>Border</p></li><li><p>Shadow</p></li><li><p>Responsive behavior</p></li><li><p>Visibility</p></li><li><p>Motion</p></li><li><p>Advanced settings</p></li></ul><p>Controls are exposed according to the actual capabilities of the selected block.</p><hr><h1>🎨 Visual Editing Features</h1><p>The visual editing system includes:</p><h3>Copy Style / Paste Style</h3><p>Copy visual styling from one block and apply it to another without copying content.</p><h3>Visual Spacing</h3><p>Adjust spacing visually while editing the page.</p><h3>Column Resize</h3><p>Use visual width presets for supported columns.</p><h3>Hover Editing</h3><p>Edit supported hover states without modifying the normal state.</p><h3>Motion</h3><p>Use the existing Paksa motion system with reduced-motion support.</p><h3>Visual Selection</h3><p>Canvas overlays identify the currently targeted block.</p><h3>Alignment Guides</h3><p>Visual guides assist with layout alignment.</p><hr><h1>🏗️ Theme Architecture</h1><p>Paksa Theme follows a modular architecture.</p><p>Core areas include:</p><pre><code class="language-text">Theme
│
├── theme.json
├── functions.php
├── templates/
├── parts/
├── patterns/
├── inc/
├── assets/
│   ├── css/
│   └── js/
├── styles/
└── documentation/
</code></pre><p>The exact repository structure should always be considered authoritative because the architecture evolves between versions.</p><hr><h1>📦 Content &amp; Code Separation</h1><p>One of the fundamental design principles is the separation of <strong>theme code from website content</strong>.</p><h3>GitHub</h3><p>GitHub contains:</p><ul><li><p>PHP</p></li><li><p>CSS</p></li><li><p>JavaScript</p></li><li><p>Theme configuration</p></li><li><p>Patterns</p></li><li><p>Templates</p></li><li><p>Components</p></li><li><p>Architecture</p></li></ul><h3>WordPress Database</h3><p>The WordPress installation contains:</p><ul><li><p>Pages</p></li><li><p>Posts</p></li><li><p>Products</p></li><li><p>Services</p></li><li><p>Media</p></li><li><p>Menus</p></li><li><p>Customizer settings</p></li><li><p>Global Styles</p></li><li><p>Client-specific content</p></li></ul><p>This makes the theme suitable for deployment across multiple independent websites.</p><hr><h1>🔐 Update-Safe Architecture</h1><p>Theme updates are designed to replace code without destroying client content.</p><p>The architecture preserves:</p><ul><li><p>WordPress content</p></li><li><p>CPT records</p></li><li><p>Metadata</p></li><li><p>Menus</p></li><li><p>Media</p></li><li><p>Site settings</p></li><li><p>Global Styles</p></li></ul><p>Database changes, when required, must be implemented through explicit, versioned, idempotent migrations.</p><p>Client content should never be embedded into theme releases.</p><hr><h1>🧱 Custom Content Models</h1><p>Paksa Theme supports structured content through native WordPress architecture.</p><p>Current major content models include:</p><h3>Products</h3><pre><code class="language-text">paksa_product
</code></pre><p>URL structure:</p><pre><code class="language-text">/solutions/{slug}/
</code></pre><h3>Services</h3><pre><code class="language-text">paksa_service
</code></pre><p>URL structure:</p><pre><code class="language-text">/services/{slug}/
</code></pre><p>Products and services can be composed into reusable visual layouts and patterns.</p><p>Existing database contracts and <code inline="">paksa_*</code> identifiers are intentionally preserved for compatibility.</p><hr><h1>🧭 Navigation &amp; Site Chrome</h1><p>The theme includes an extensible site-chrome system supporting:</p><ul><li><p>Header variants</p></li><li><p>Footer variants</p></li><li><p>Announcement bars</p></li><li><p>Navigation styles</p></li><li><p>Responsive navigation</p></li><li><p>Sticky header behavior</p></li><li><p>Footer layouts</p></li><li><p>Mobile navigation</p></li><li><p>Header appearance controls</p></li><li><p>Logo sizing</p></li><li><p>Contact information</p></li><li><p>WhatsApp integration</p></li></ul><p>The system bridges existing Customizer controls with the FSE architecture where appropriate.</p><hr><h1>⚡ Performance &amp; Editor Architecture</h1><p>The visual system is designed for large and complex pages.</p><p>Key principles include:</p><ul><li><p>Event delegation</p></li><li><p><code inline="">requestAnimationFrame</code></p></li><li><p>Gutenberg selectors</p></li><li><p>Gutenberg data stores</p></li><li><p>React state where appropriate</p></li><li><p>Memoized derived state</p></li><li><p>No uncontrolled polling</p></li><li><p>Native undo/redo</p></li><li><p>Editor-only visual state</p></li><li><p>Scoped CSS</p></li><li><p>Reduced-motion support</p></li></ul><p>The editor should enhance Gutenberg rather than fight against it.</p><hr><h1>♿ Accessibility</h1><p>Accessibility is part of the visual editor architecture.</p><p>The system considers:</p><ul><li><p>Keyboard navigation</p></li><li><p>Focus states</p></li><li><p>ARIA labels</p></li><li><p>Screen-reader labels</p></li><li><p>Reduced motion</p></li><li><p>Accessible buttons</p></li><li><p>Non-color-only indicators</p></li><li><p>Native Gutenberg accessibility behavior</p></li></ul><p>Visual enhancements must not prevent normal WordPress editing.</p><hr><h1>🛠️ Development Philosophy</h1><p>Paksa Theme follows several core principles:</p><h3>Native First</h3><p>Prefer WordPress APIs over custom abstractions.</p><h3>Single Source of Truth</h3><p>Do not duplicate data that WordPress already owns.</p><h3>Reuse Before Rebuild</h3><p>Extend existing Paksa capabilities instead of creating competing implementations.</p><h3>Content Independence</h3><p>Never hardcode client-specific business content into the reusable theme.</p><h3>Progressive Enhancement</h3><p>Visual features enhance the native editor without replacing Gutenberg.</p><h3>Backward Compatibility</h3><p>Existing <code inline="">paksa_*</code> contracts are preserved unless a deliberate migration is required.</p><hr><h1>📚 Documentation</h1><p>Use the Wiki navigation to explore individual systems and implementation phases.</p><p>Suggested documentation areas:</p><ul><li><p><a href="https://chatgpt.com/c/Architecture">Architecture</a></p></li><li><p><a href="https://chatgpt.com/c/Visual-System">Visual System</a></p></li><li><p><a href="https://chatgpt.com/c/Global-Styles">Global Styles</a></p></li><li><p><a href="https://chatgpt.com/c/Visual-Builder">Visual Builder</a></p></li><li><p><a href="https://chatgpt.com/c/Section-Builder">Section Builder</a></p></li><li><p><a href="https://chatgpt.com/c/Navigator">Navigator</a></p></li><li><p><a href="https://chatgpt.com/c/Responsive-Editing">Responsive Editing</a></p></li><li><p><a href="https://chatgpt.com/c/Pattern-Library">Pattern Library</a></p></li><li><p><a href="https://chatgpt.com/c/Theme-Development">Theme Development</a></p></li><li><p><a href="https://chatgpt.com/c/Content-Architecture">Content Architecture</a></p></li><li><p><a href="https://chatgpt.com/c/Update-Architecture">Update Architecture</a></p></li><li><p><a href="https://chatgpt.com/c/Phase-History">Phase History</a></p></li></ul><hr><h1>🚀 Development Roadmap</h1><p>Paksa Theme is developed incrementally through versioned implementation phases.</p><p>The visual system has evolved through successive phases covering:</p><pre><code class="language-text">Reusable Theme Architecture
        ↓
Visual Design System
        ↓
Advanced Native Blocks
        ↓
Responsive Controls
        ↓
Visual Canvas
        ↓
Navigator
        ↓
Section Builder
        ↓
Global Styles Manager
        ↓
Elementor-Class Visual Builder
        ↓
Future Visual Editing Capabilities
</code></pre><p>Each phase builds on the existing architecture rather than replacing it.</p><hr><h1>🤝 Contributing</h1><p>Before making changes:</p><ol><li><p>Inspect the existing implementation.</p></li><li><p>Understand the current architecture.</p></li><li><p>Reuse existing helpers and contracts.</p></li><li><p>Avoid duplicate systems.</p></li><li><p>Preserve backward compatibility.</p></li><li><p>Keep client content out of the theme.</p></li><li><p>Use native WordPress APIs whenever possible.</p></li><li><p>Test changes against the existing editor architecture.</p></li></ol><p>For architectural changes, document the reason and impact before introducing a new abstraction.</p><hr><h2>Project Information</h2>
Property | Value
-- | --
Project | Paksa Theme
Platform | WordPress
Editor | Gutenberg
Architecture | Gutenberg / FSE
Visual Builder | Native Paksa Visual System
Global Styles | WordPress Global Styles
Design Tokens | theme.json
Reusable Content | Native WordPress Patterns
Elementor Required | No
Current Version | 3.4.0
Developer | Paksa IT Solutions

<hr><h2>Related</h2><p><strong>Paksa IT Solutions</strong></p><p><a href="https://paksa.com.pk/">https://paksa.com.pk/</a></p><hr><blockquote><p><strong>Paksa Theme</strong> — A native WordPress foundation for building modern, reusable, visually editable websites.</p></blockquote></body></html><!--EndFragment-->
</body>
</html># Paksa Theme

**A production-grade, reusable WordPress theme framework built with native Gutenberg and Full Site Editing (FSE).**

Paksa Theme is designed to provide an **Elementor-class visual website-building experience without depending on Elementor or another third-party page builder**. It extends WordPress's native block editor with a comprehensive visual editing system while preserving the native WordPress architecture underneath.

---

## 🚀 What is Paksa Theme?

Paksa Theme is more than a traditional WordPress theme. It is a reusable **visual website-building framework** designed for agencies, businesses, developers, and client websites.

The architecture separates:

* **Theme code** — maintained in GitHub
* **Design system** — powered by `theme.json` and WordPress Global Styles
* **Client content** — stored in the WordPress database
* **Visual editing** — powered by native Gutenberg/FSE
* **Reusable compositions** — powered by native WordPress patterns and reusable blocks
* **Business functionality** — implemented through modular WordPress components

This allows the same theme architecture to be deployed across different websites without embedding one client's content into the theme itself.

---

## ✨ Core Capabilities

### Visual Website Builder

Paksa Theme extends the native Gutenberg editor with an advanced visual-building workflow.

Features include:

* Visual section building
* Container-based layouts
* Nested containers
* Multi-column layouts
* Visual layout presets
* Contextual editing
* Visual block targeting
* Canvas overlays
* Breadcrumb navigation
* Visual spacing controls
* Container width controls
* Column resizing
* Alignment controls
* Responsive layout controls
* Desktop / Tablet / Mobile preview
* Responsive visibility
* Block duplication and movement
* Copy Style / Paste Style
* Empty-section insertion tools
* Pattern insertion
* Reusable compositions

The objective is an **Elementor-class editing experience implemented through native Gutenberg APIs**.

---

# 🎨 Design System

Paksa Theme uses WordPress's native design-system architecture rather than maintaining a separate proprietary token database.

The design system is built around:

```text
theme.json
    ↓
WordPress Global Styles
    ↓
Style Variations
    ↓
Native Block Styles
    ↓
Paksa Visual Editor
```

Supported design-system areas include:

* Colors
* Gradients
* Typography
* Font families
* Fluid typography
* Spacing
* Layout widths
* Border radius
* Shadows
* Buttons
* Cards
* Forms
* Motion
* Responsive behavior

The theme also provides multiple visual personalities through native WordPress style variations.

---

# 🌐 Global Styles & Local Overrides

Paksa Theme distinguishes between **global design decisions** and **local block customizations**.

### Global Styles

Global styling is managed through the native WordPress Global Styles system.

The editor provides access to:

* Global color references
* Typography scale
* Layout widths
* Spacing scale
* Radius tokens
* Shadow presets
* Style variations

### Local Overrides

Individual blocks can override global settings when required.

Paksa Theme identifies local overrides and provides controls to:

```text
Reset Override
Reset All to Global
```

Resetting an override removes only the local value and does not modify the global design system.

---

# 📐 Responsive Design

Responsive editing is integrated directly into the visual editor.

Supported editing modes include:

```text
Desktop
Tablet
Mobile
```

Responsive capabilities include:

* Column configuration
* Responsive stacking
* Width presets
* Visibility controls
* Spacing
* Alignment
* Layout behavior
* Mobile-specific composition

The responsive system uses actual Gutenberg block attributes and native WordPress styles rather than maintaining a separate responsive database.

---

# 🧩 Native Block Architecture

Paksa Theme is built around the WordPress block tree.

The fundamental architecture is:

```text
Page
│
├── Section
│   └── Container
│       ├── Heading
│       ├── Paragraph
│       └── Button
│
├── Section
│   └── Columns
│       ├── Column
│       │   ├── Image
│       │   └── Text
│       │
│       └── Column
│           ├── Heading
│           └── Button
│
└── Section
    └── Pattern
```

The actual Gutenberg block tree remains the **single source of truth**.

Paksa Theme does not maintain a second page-builder representation.

---

# 🧱 Paksa Visual Architecture

The visual editor is organized around the existing:

```javascript
window.paksaVisual
```

architecture.

Major capabilities include:

```text
paksaVisual
│
├── CANVAS
│   ├── Selection
│   ├── Overlay
│   ├── Breadcrumbs
│   ├── Container boundaries
│   └── Visual guides
│
├── GLOBAL
│   ├── Global Styles
│   ├── Style Variations
│   ├── Override detection
│   └── Reset to Global
│
└── BUILDER
    ├── Sections
    ├── Containers
    ├── Layouts
    ├── Responsive editing
    └── Composition
```

Existing capabilities are extended rather than duplicated as the visual system evolves.

---

# 🧭 Navigator

Paksa Theme includes a visual Navigator for navigating complex block structures.

It provides:

* Block hierarchy
* Sections
* Containers
* Columns
* Content blocks
* Search
* Selection
* Expand / collapse
* Contextual actions
* Inline naming
* Move
* Duplicate
* Delete

The Navigator operates against the actual Gutenberg block tree.

---

# 🧰 Section Builder

The Section Builder provides a visual workflow for constructing page sections.

Users can select layouts such as:

```text
1 Column
2 Columns
3 Columns
4 Columns
50 / 50
60 / 40
40 / 60
Content + Sidebar
```

It also provides access to registered WordPress patterns and page starters.

Patterns are inserted using native WordPress block APIs.

---

# 🧩 Pattern Library

Paksa Theme provides a reusable pattern architecture for common website sections.

Pattern categories include areas such as:

* Hero
* Content
* Features
* Services
* Products
* Testimonials
* Pricing
* CTA
* Contact
* FAQ
* Blog
* Footer
* Layouts

The pattern system uses the WordPress pattern registry rather than a proprietary pattern database.

---

# 🔄 Reusable Patterns

Sections and compositions can be saved using WordPress's native reusable-pattern infrastructure.

This allows teams to create reusable components that can be inserted across pages.

The architecture uses:

```text
wp_block
```

and native WordPress APIs.

No custom Paksa reusable-content database is required.

---

# 🎛️ Contextual Editing

Paksa Theme adds contextual controls around selected blocks.

Depending on the selected block, users can access controls for:

* Layout
* Spacing
* Alignment
* Typography
* Color
* Background
* Border
* Shadow
* Responsive behavior
* Visibility
* Motion
* Advanced settings

Controls are exposed according to the actual capabilities of the selected block.

---

# 🎨 Visual Editing Features

The visual editing system includes:

### Copy Style / Paste Style

Copy visual styling from one block and apply it to another without copying content.

### Visual Spacing

Adjust spacing visually while editing the page.

### Column Resize

Use visual width presets for supported columns.

### Hover Editing

Edit supported hover states without modifying the normal state.

### Motion

Use the existing Paksa motion system with reduced-motion support.

### Visual Selection

Canvas overlays identify the currently targeted block.

### Alignment Guides

Visual guides assist with layout alignment.

---

# 🏗️ Theme Architecture

Paksa Theme follows a modular architecture.

Core areas include:

```text
Theme
│
├── theme.json
├── functions.php
├── templates/
├── parts/
├── patterns/
├── inc/
├── assets/
│   ├── css/
│   └── js/
├── styles/
└── documentation/
```

The exact repository structure should always be considered authoritative because the architecture evolves between versions.

---

# 📦 Content & Code Separation

One of the fundamental design principles is the separation of **theme code from website content**.

### GitHub

GitHub contains:

* PHP
* CSS
* JavaScript
* Theme configuration
* Patterns
* Templates
* Components
* Architecture

### WordPress Database

The WordPress installation contains:

* Pages
* Posts
* Products
* Services
* Media
* Menus
* Customizer settings
* Global Styles
* Client-specific content

This makes the theme suitable for deployment across multiple independent websites.

---

# 🔐 Update-Safe Architecture

Theme updates are designed to replace code without destroying client content.

The architecture preserves:

* WordPress content
* CPT records
* Metadata
* Menus
* Media
* Site settings
* Global Styles

Database changes, when required, must be implemented through explicit, versioned, idempotent migrations.

Client content should never be embedded into theme releases.

---

# 🧱 Custom Content Models

Paksa Theme supports structured content through native WordPress architecture.

Current major content models include:

### Products

```text
paksa_product
```

URL structure:

```text
/solutions/{slug}/
```

### Services

```text
paksa_service
```

URL structure:

```text
/services/{slug}/
```

Products and services can be composed into reusable visual layouts and patterns.

Existing database contracts and `paksa_*` identifiers are intentionally preserved for compatibility.

---

# 🧭 Navigation & Site Chrome

The theme includes an extensible site-chrome system supporting:

* Header variants
* Footer variants
* Announcement bars
* Navigation styles
* Responsive navigation
* Sticky header behavior
* Footer layouts
* Mobile navigation
* Header appearance controls
* Logo sizing
* Contact information
* WhatsApp integration

The system bridges existing Customizer controls with the FSE architecture where appropriate.

---

# ⚡ Performance & Editor [Architecture](https://chatgpt.com/c/Architecture)

The visual system is designed for large and complex pages.

Key principles include:

* Event delegation
* `requestAnimationFrame`
* Gutenberg selectors
* Gutenberg data stores
* React state where appropriate
* Memoized derived state
* No uncontrolled polling
* Native undo/redo
* Editor-only visual state
* Scoped CSS
* Reduced-motion support

The editor should enhance Gutenberg rather than fight against it.

---

# ♿ Accessibility

Accessibility is part of the visual editor architecture.

The system considers:

* Keyboard navigation
* Focus states
* ARIA labels
* Screen-reader labels
* Reduced motion
* Accessible buttons
* Non-color-only indicators
* Native Gutenberg accessibility behavior

Visual enhancements must not prevent normal WordPress editing.

---

# 🛠️ Development Philosophy

Paksa Theme follows several core principles:

### Native First

Prefer WordPress APIs over custom abstractions.

### Single Source of Truth

Do not duplicate data that WordPress already owns.

### Reuse Before Rebuild

Extend existing Paksa capabilities instead of creating competing implementations.

### Content Independence

Never hardcode client-specific business content into the reusable theme.

### Progressive Enhancement

Visual features enhance the native editor without replacing Gutenberg.

### Backward Compatibility

Existing `paksa_*` contracts are preserved unless a deliberate migration is required.

---

# 📚 Documentation

Use the Wiki navigation to explore individual systems and implementation phases.

Suggested documentation areas:

* [Architecture](Architecture)
* [[Visual System](https://chatgpt.com/c/Visual-System)](Visual-System)
* [[Global Styles](https://chatgpt.com/c/Global-Styles)](Global-Styles)
* [[Visual Builder](https://chatgpt.com/c/Visual-Builder)](Visual-Builder)
* [[Section Builder](https://chatgpt.com/c/Section-Builder)](Section-Builder)
* [[Navigator](https://chatgpt.com/c/Navigator)](Navigator)
* [[Responsive Editing](https://chatgpt.com/c/Responsive-Editing)](Responsive-Editing)
* [[Pattern Library](https://chatgpt.com/c/Pattern-Library)](Pattern-Library)
* [[Theme Development](https://chatgpt.com/c/Theme-Development)](Theme-Development)
* [[Content Architecture](https://chatgpt.com/c/Content-Architecture)](Content-Architecture)
* [[Update Architecture](https://chatgpt.com/c/Update-Architecture)](Update-Architecture)
* [[Phase History](https://chatgpt.com/c/Phase-History)](Phase-History)

---

# 🚀 Development Roadmap

Paksa Theme is developed incrementally through versioned implementation phases.

The visual system has evolved through successive phases covering:

```text
Reusable Theme Architecture
        ↓
Visual Design System
        ↓
Advanced Native Blocks
        ↓
Responsive Controls
        ↓
Visual Canvas
        ↓
Navigator
        ↓
Section Builder
        ↓
Global Styles Manager
        ↓
Elementor-Class Visual Builder
        ↓
Future Visual Editing Capabilities
```

Each phase builds on the existing architecture rather than replacing it.

---

# 🤝 Contributing

Before making changes:

1. Inspect the existing implementation.
2. Understand the current architecture.
3. Reuse existing helpers and contracts.
4. Avoid duplicate systems.
5. Preserve backward compatibility.
6. Keep client content out of the theme.
7. Use native WordPress APIs whenever possible.
8. Test changes against the existing editor architecture.

For architectural changes, document the reason and impact before introducing a new abstraction.

---

## Project Information

| Property           | Value                      |
| ------------------ | -------------------------- |
| Project            | Paksa Theme                |
| Platform           | WordPress                  |
| Editor             | Gutenberg                  |
| Architecture       | Gutenberg / FSE            |
| Visual Builder     | Native Paksa Visual System |
| Global Styles      | WordPress Global Styles    |
| Design Tokens      | `theme.json`               |
| Reusable Content   | Native WordPress Patterns  |
| Elementor Required | No                         |
| Current Version    | 3.4.0                      |
| Developer          | Paksa IT Solutions         |

---

## Related

**Paksa IT Solutions**

https://paksa.com.pk/

---

> **Paksa Theme** — A native WordPress foundation for building modern, reusable, visually editable websites.