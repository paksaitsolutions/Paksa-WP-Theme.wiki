# API Reference

## Overview

This document provides a comprehensive reference to all functions, hooks, and APIs available in the Paksa IT Solutions WordPress theme.

## Template Functions

### `paksa_get_logo()`

Get theme logo with fallback to text.

**Parameters:**
- `$args` (array) - Logo arguments
  - `class` (string) - CSS class for logo
  - `show_text` (bool) - Whether to show text logo
  - `link` (string) - Logo link URL

**Returns:** string - Logo HTML

**Example:**
```php
echo paksa_get_logo(array(
    'class' => 'footer-logo',
    'show_text' => true
));
```

### `paksa_breadcrumbs()`

Display breadcrumbs with SEO plugin compatibility.

**Parameters:** None

**Returns:** void (outputs HTML)

**Example:**
```php
paksa_breadcrumbs();
```

### `paksa_post_meta()`

Display post meta information.

**Parameters:**
- `$args` (array) - Display options
  - `show_date` (bool) - Show post date
  - `show_author` (bool) - Show post author
  - `show_categories` (bool) - Show categories
  - `show_tags` (bool) - Show tags
  - `separator` (string) - Meta separator

**Returns:** void (outputs HTML)

**Example:**
```php
paksa_post_meta(array(
    'show_date' => true,
    'show_author' => true,
    'show_categories' => true
));
```

### `paksa_post_thumbnail()`

Display post thumbnail with fallback.

**Parameters:**
- `$size` (string) - Image size
- `$attr` (array) - Image attributes

**Returns:** void (outputs HTML)

**Example:**
```php
paksa_post_thumbnail('paksa-large', array(
    'class' => 'featured-image'
));
```

### `paksa_get_capability_icon()`

Get SVG icon for capability section.

**Parameters:**
- `$name` (string) - Icon name (enterprise, custom, ai, bi, ecommerce, integration)

**Returns:** string - SVG HTML

**Example:**
```php
echo paksa_get_capability_icon('ai');
```

### `paksa_get_intelligence_icon()`

Get SVG icon for intelligence section.

**Parameters:**
- `$name` (string) - Icon name (kpi, predict, anomaly, recommend)

**Returns:** string - SVG HTML

**Example:**
```php
echo paksa_get_intelligence_icon('predict');
```

### `paksa_get_why_icon()`

Get SVG icon for "Why Paksa" section.

**Parameters:**
- `$name` (string) - Icon name (business, intelligent, scalable, connected, security, partnership)

**Returns:** string - SVG HTML

**Example:**
```php
echo paksa_get_why_icon('security');
```

### `paksa_get_industry_icon()`

Get SVG icon for industry section.

**Parameters:**
- `$name` (string) - Icon name (manufacturing, distribution, retail, ecommerce, agriculture, healthcare, hospitality, services, trading, enterprise)

**Returns:** string - SVG HTML

**Example:**
```php
echo paksa_get_industry_icon('healthcare');
```

### `paksa_get_outcome_icon()`

Get SVG icon for outcomes section.

**Parameters:**
- `$name` (string) - Icon name (automation, visibility, integration, intelligence, scalable, control)

**Returns:** string - SVG HTML

**Example:**
```php
echo paksa_get_outcome_icon('automation');
```

### `paksa_get_option()`

Get customizer option with fallback.

**Parameters:**
- `$key` (string) - Option key
- `$fallback` (string) - Fallback value

**Returns:** string - Option value

**Example:**
```php
$hero_heading = paksa_get_option('paksa_hero_heading', 'Default Heading');
```

## Custom Post Type Functions

### Product CPT

#### Registration

**Function:** `paksa_register_product_cpt()`  
**Hook:** `init`  
**File:** `inc/cpt.php`

**Post Type:** `paksa_product`  
**Rewrite Slug:** `solutions`  
**Archive:** `/solutions/`  
**Single:** `/solutions/{slug}/`

#### Taxonomy Registration

**Function:** `paksa_register_product_taxonomy()`  
**Hook:** `init`  
**File:** `inc/cpt.php`

**Taxonomy:** `paksa_product_cat`  
**Rewrite Slug:** `solutions/category`

### Service CPT

#### Registration

**Function:** `paksa_register_service_cpt()`  
**Hook:** `init`  
**File:** `inc/service-cpt.php`

**Post Type:** `paksa_service`  
**Rewrite Slug:** `services`  
**Archive:** `/services/`  
**Single:** `/services/{slug}/`

#### Taxonomy Registration

**Function:** `paksa_register_service_taxonomy()`  
**Hook:** `init`  
**File:** `inc/service-cpt.php`

**Taxonomy:** `paksa_service_cat`  
**Rewrite Slug:** `services/category`

## Hooks

### Actions

#### `paksa_before_header`

Fires before the site header.

**Parameters:** None  
**Priority:** 10

**Example:**
```php
add_action('paksa_before_header', function() {
    echo '<div class="top-bar">Announcement</div>';
});
```

#### `paksa_after_header`

Fires after the site header.

**Parameters:** None  
**Priority:** 10

**Example:**
```php
add_action('paksa_after_header', function() {
    echo '<div class="hero-banner">Banner</div>';
});
```

#### `paksa_before_footer`

Fires before the site footer.

**Parameters:** None  
**Priority:** 10

**Example:**
```php
add_action('paksa_before_footer', function() {
    echo '<div class="pre-footer">Content</div>';
});
```

#### `paksa_after_footer`

Fires after the site footer.

**Parameters:** None  
**Priority:** 10

**Example:**
```php
add_action('paksa_after_footer', function() {
    echo '<div class="post-footer">Content</div>';
});
```

### Filters

#### `paksa_logo_args`

Filter logo arguments.

**Parameters:**
- `$args` (array) - Logo arguments

**Example:**
```php
add_filter('paksa_logo_args', function($args) {
    $args['class'] = 'custom-logo-class';
    return $args;
});
```

#### `paksa_breadcrumb_separator`

Filter breadcrumb separator.

**Parameters:**
- `$separator` (string) - Separator HTML

**Example:**
```php
add_filter('paksa_breadcrumb_separator', function($separator) {
    return '<li class="separator">/</li>';
});
```

## Customizer Settings

### Homepage Panel

#### Hero Section

- `paksa_hero_eyebrow` - Hero eyebrow text
- `paksa_hero_heading` - Hero heading
- `paksa_hero_subheading` - Hero subheading
- `paksa_hero_description` - Hero description
- `paksa_hero_cta_primary_text` - Primary CTA text
- `paksa_hero_cta_primary_url` - Primary CTA URL
- `paksa_hero_cta_secondary_text` - Secondary CTA text
- `paksa_hero_cta_secondary_url` - Secondary CTA URL

#### Trust Strip

- `paksa_trust_item_1` through `paksa_trust_item_6` - Trust items

#### Business Challenge

- `paksa_challenge_eyebrow` - Challenge eyebrow
- `paksa_challenge_heading` - Challenge heading
- `paksa_challenge_description` - Challenge description
- `paksa_challenge_transition` - Transition statement
- `paksa_challenge_problem_1` through `paksa_challenge_problem_6` - Problem items

#### Capabilities

- `paksa_capabilities_eyebrow` - Capabilities eyebrow
- `paksa_capabilities_heading` - Capabilities heading
- `paksa_capabilities_description` - Capabilities description

#### Process

- `paksa_process_eyebrow` - Process eyebrow
- `paksa_process_heading` - Process heading
- `paksa_process_description` - Process description

#### Why Paksa

- `paksa_why_eyebrow` - Why eyebrow
- `paksa_why_heading` - Why heading
- `paksa_why_description` - Why description

#### Industries

- `paksa_industries_eyebrow` - Industries eyebrow
- `paksa_industries_heading` - Industries heading
- `paksa_industries_description` - Industries description

#### FAQ

- `paksa_faq_eyebrow` - FAQ eyebrow
- `paksa_faq_heading` - FAQ heading

#### Final CTA

- `paksa_cta_eyebrow` - CTA eyebrow
- `paksa_cta_heading` - CTA heading
- `paksa_cta_description` - CTA description
- `paksa_cta_primary_text` - Primary button text
- `paksa_cta_primary_url` - Primary button URL
- `paksa_cta_secondary_text` - Secondary button text
- `paksa_cta_secondary_url` - Secondary button URL

### Global Settings Panel

#### Contact Information

- `paksa_phone` - Phone number
- `paksa_email` - Email address
- `paksa_address` - Physical address
- `paksa_whatsapp_url` - WhatsApp URL

#### Social Media

- `paksa_social_facebook` - Facebook URL
- `paksa_social_twitter` - Twitter URL
- `paksa_social_linkedin` - LinkedIn URL
- `paksa_social_github` - GitHub URL

## Custom Fields

### Product Meta Fields

- `_paksa_prod_tagline` - Product tagline
- `_paksa_prod_category_label` - Category label
- `_paksa_prod_badge` - Badge text
- `_paksa_prod_hero_heading` - Hero heading
- `_paksa_prod_hero_eyebrow` - Hero eyebrow
- `_paksa_prod_related_services` - Related service IDs

**Retrieval:**
```php
$tagline = get_post_meta(get_the_ID(), '_paksa_prod_tagline', true);
```

### Service Meta Fields

- `_paksa_svc_tagline` - Service tagline
- `_paksa_svc_category_label` - Category label
- `_paksa_svc_badge` - Badge text
- `_paksa_svc_hero_heading` - Hero heading
- `_paksa_svc_hero_eyebrow` - Hero eyebrow
- `_paksa_svc_hero_description` - Hero description
- `_paksa_svc_overview_content` - Overview content
- `_paksa_svc_features_list` - Features list
- `_paksa_svc_related_products` - Related product IDs

**Retrieval:**
```php
$tagline = get_post_meta(get_the_ID(), '_paksa_svc_tagline', true);
```

## REST API Endpoints

### Products

#### Get All Products

**Endpoint:** `GET /wp-json/wp/v2/paksa_product`

**Response:**
```json
[
  {
    "id": 123,
    "title": { "rendered": "Product Name" },
    "content": { "rendered": "Product content" },
    "meta": {
      "_paksa_prod_tagline": "Product tagline"
    }
  }
]
```

#### Get Single Product

**Endpoint:** `GET /wp-json/wp/v2/paksa_product/{id}`

**Parameters:**
- `id` (int) - Product ID

#### Get Products by Category

**Endpoint:** `GET /wp-json/wp/v2/paksa_product?paksa_product_cat={slug}`

**Parameters:**
- `paksa_product_cat` (string) - Category slug

### Services

#### Get All Services

**Endpoint:** `GET /wp-json/wp/v2/paksa_service`

**Response:**
```json
[
  {
    "id": 456,
    "title": { "rendered": "Service Name" },
    "content": { "rendered": "Service content" },
    "meta": {
      "_paksa_svc_tagline": "Service tagline"
    }
  }
]
```

#### Get Single Service

**Endpoint:** `GET /wp-json/wp/v2/paksa_service/{id}`

**Parameters:**
- `id` (int) - Service ID

#### Get Services by Category

**Endpoint:** `GET /wp-json/wp/v2/paksa_service?paksa_service_cat={slug}`

**Parameters:**
- `paksa_service_cat` (string) - Category slug

### Taxonomies

#### Product Categories

**Endpoint:** `GET /wp-json/wp/v2/paksa_product_cat`

#### Service Categories

**Endpoint:** `GET /wp-json/wp/v2/paksa_service_cat`

## CSS Variables

### Colors

```css
--pk-primary: #1a365d;
--pk-primary-hover: #2a4a7f;
--pk-primary-active: #0d1f3c;
--pk-secondary: #2b6cb0;
--pk-secondary-hover: #2c5282;
--pk-accent: #00b5d8;
--pk-accent-hover: #0097b5;
--pk-accent-active: #007a94;
--pk-accent-light: #e6f9fd;
```

### Backgrounds

```css
--pk-bg: #ffffff;
--pk-bg-alt: #f7fafc;
--pk-bg-dark: #1a202c;
--pk-bg-dark-alt: #2d3748;
```

### Text

```css
--pk-text: #1a202c;
--pk-text-secondary: #4a5568;
--pk-text-muted: #718096;
--pk-text-inverse: #ffffff;
--pk-text-inverse-muted: #a0aec0;
--pk-text-link: #2b6cb0;
--pk-text-link-hover: #1a4a7a;
```

### Spacing

```css
--pk-space-1: 0.25rem;
--pk-space-2: 0.5rem;
--pk-space-3: 0.75rem;
--pk-space-4: 1rem;
--pk-space-5: 1.25rem;
--pk-space-6: 1.5rem;
--pk-space-8: 2rem;
--pk-space-10: 2.5rem;
--pk-space-12: 3rem;
--pk-space-16: 4rem;
--pk-space-20: 5rem;
--pk-space-24: 6rem;
--pk-space-32: 8rem;
```

### Typography

```css
--pk-font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
```

### Border Radius

```css
--pk-radius-sm: 4px;
--pk-radius-md: 8px;
--pk-radius-lg: 16px;
--pk-radius-xl: 24px;
--pk-radius-full: 9999px;
```

### Shadows

```css
--pk-shadow-sm: 0 1px 3px rgba(26, 32, 44, 0.08);
--pk-shadow-md: 0 4px 12px rgba(26, 32, 44, 0.1);
--pk-shadow-lg: 0 8px 24px rgba(26, 32, 44, 0.12);
--pk-shadow-xl: 0 16px 48px rgba(26, 32, 44, 0.16);
```

### Transitions

```css
--pk-transition-fast: 150ms ease;
--pk-transition-base: 250ms ease;
--pk-transition-slow: 350ms ease;
```

## JavaScript API

### Mobile Navigation

#### `paksaInitMobileNav()`

Initialize mobile navigation.

**Example:**
```javascript
document.addEventListener('DOMContentLoaded', () => {
    paksaInitMobileNav();
});
```

### Animations

#### `paksaInitAnimations()`

Initialize scroll-triggered animations.

**Example:**
```javascript
document.addEventListener('DOMContentLoaded', () => {
    paksaInitAnimations();
});
```

### FAQ Accordion

#### `paksaInitFAQ()`

Initialize FAQ accordion functionality.

**Example:**
```javascript
document.addEventListener('DOMContentLoaded', () => {
    paksaInitFAQ();
});
```

## Constants

### Theme Constants

```php
PAKSA_THEME_VERSION    // Theme version (1.0.0)
PAKSA_THEME_DIR        // Theme directory path
PAKSA_THEME_URI        // Theme directory URL
```

### Image Sizes

```php
'paksa-thumb'   // 375×250 (cropped)
'paksa-medium'  // 768×512 (cropped)
'paksa-large'   // 1280×720 (cropped)
```

## Helper Functions

### `paksa_customizer_text()`

Register text setting and control in Customizer.

**Parameters:**
- `$wp_customize` (object) - WP_Customize_Manager instance
- `$id` (string) - Setting ID
- `$section` (string) - Section ID
- `$label` (string) - Control label
- `$default` (string) - Default value

**File:** `inc/customizer.php`

### `paksa_customizer_textarea()`

Register textarea setting and control in Customizer.

**Parameters:**
- `$wp_customize` (object) - WP_Customize_Manager instance
- `$id` (string) - Setting ID
- `$section` (string) - Section ID
- `$label` (string) - Control label
- `$default` (string) - Default value

**File:** `inc/customizer.php`

## Security Functions

### `paksa_security_headers()`

Add security headers to HTTP response.

**Headers Added:**
- X-Content-Type-Options: nosniff
- X-Frame-Options: SAMEORIGIN
- X-XSS-Protection: 1; mode=block
- Referrer-Policy: strict-origin-when-cross-origin
- Permissions-Policy: camera=(), microphone=(), geolocation=()

**Hook:** `send_headers`  
**File:** `inc/security.php`

### `paksa_remove_wp_version()`

Remove WordPress version from head.

**Hook:** `the_generator`  
**File:** `inc/security.php`

## Performance Functions

### `paksa_enable_lazy_loading()`

Add lazy loading attributes to images.

**Hook:** `wp_get_attachment_image_attributes`  
**File:** `inc/performance.php`

### `paksa_disable_emojis()`

Disable emoji scripts and styles.

**Hook:** `init`  
**File:** `inc/performance.php`

## Accessibility Functions

### `paksa_skip_link()`

Output skip-to-content link.

**File:** `inc/accessibility.php`

### `paksa_body_class()`

Add accessibility classes to body.

**Hook:** `body_class`  
**File:** `inc/accessibility.php`

## SEO Functions

### `paksa_opengraph()`

Output Open Graph meta tags.

**Hook:** `wp_head`  
**File:** `inc/template-functions.php`

### `paksa_organization_schema()`

Output Schema.org Organization markup.

**Hook:** `wp_head`  
**File:** `inc/template-functions.php`

### `paksa_website_schema()`

Output Schema.org WebSite markup.

**Hook:** `wp_head`  
**File:** `inc/template-functions.php`
