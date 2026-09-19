# Theme Customization

## Overview

The Paksa IT Solutions theme provides multiple layers of customization, from simple WordPress Customizer settings to advanced code modifications. This guide covers all customization options.

## WordPress Customizer

The easiest way to customize the theme is through the WordPress Customizer.

### Accessing Customizer

1. Log in to WordPress admin
2. Navigate to **Appearance → Customize**
3. Or click **Customize** in the admin bar

### Homepage Customization

The homepage content is entirely managed through the Customizer under the **Homepage** panel.

#### Hero Section

**Location:** Customize → Homepage → Hero Section

**Settings:**
- **Eyebrow Label:** Small text above heading (e.g., "Enterprise Technology Solutions")
- **Main Heading:** Large hero heading
- **Sub-heading Lines:** Multi-line text below heading
- **Description:** Hero description text
- **Primary CTA Text:** Main button text
- **Primary CTA URL:** Main button link
- **Secondary CTA Text:** Secondary button text
- **Secondary CTA URL:** Secondary button link

#### Trust Strip

**Location:** Customize → Homepage → Trust / Capability Strip

**Settings:**
- **Capability 1-6:** Six capability labels displayed in a strip

#### Business Challenge Section

**Location:** Customize → Homepage → Business Challenge Section

**Settings:**
- **Eyebrow:** Section label
- **Heading:** Section heading
- **Description:** Section description
- **Transition Statement:** Bridge to solution
- **Problem 1-6:** Six problem statements

#### Capabilities Section

**Location:** Customize → Homepage → What We Build — Capabilities

**Settings:**
- **Eyebrow:** Section label
- **Heading:** Section heading
- **Description:** Section description

#### Process Section

**Location:** Customize → Homepage → How We Work — Process

**Settings:**
- **Eyebrow:** Section label
- **Heading:** Section heading
- **Description:** Section description

#### Why Paksa Section

**Location:** Customize → Homepage → Why Paksa Section

**Settings:**
- **Eyebrow:** Section label
- **Heading:** Section heading
- **Description:** Section description

#### Industries Section

**Location:** Customize → Homepage → Industries Section

**Settings:**
- **Eyebrow:** Section label
- **Heading:** Section heading
- **Description:** Section description

#### FAQ Section

**Location:** Customize → Homepage → FAQ Section

**Settings:**
- **Eyebrow:** Section label
- **Heading:** Section heading
- **FAQ items:** Managed via WordPress FAQ functionality

#### Final CTA Section

**Location:** Customize → Homepage → Final CTA Section

**Settings:**
- **Eyebrow:** Section label
- **Heading:** Section heading
- **Description:** Section description
- **Primary Button Text:** Main CTA text
- **Primary Button URL:** Main CTA link
- **Secondary Button Text:** Secondary CTA text
- **Secondary Button URL:** Secondary CTA link

### Global Site Settings

**Location:** Customize → Global Site Settings

#### Contact Information

**Settings:**
- **Phone Number:** Business phone
- **Email Address:** Contact email
- **Address:** Physical address
- **WhatsApp URL:** WhatsApp link

#### Social Media Links

**Settings:**
- **Facebook URL:** Facebook profile
- **Twitter/X URL:** Twitter profile
- **LinkedIn URL:** LinkedIn profile
- **GitHub URL:** GitHub profile

### Site Identity

**Location:** Customize → Site Identity

**Settings:**
- **Site Title:** Website name
- **Tagline:** Website tagline
- **Logo:** Upload custom logo
- **Site Icon:** Upload favicon
- **Logo Display:** Logo display options

## Color Customization

### Method 1: WordPress Customizer (Global Colors)

1. Go to **Appearance → Customize → Colors**
2. Modify global color palette
3. Changes apply across all blocks and theme elements

### Method 2: theme.json (Design Tokens)

Edit `theme.json` to modify design tokens:

```json
{
  "settings": {
    "color": {
      "palette": [
        {
          "name": "Primary",
          "slug": "primary",
          "color": "#1a365d"
        }
      ]
    }
  }
}
```

### Method 3: CSS Variables (Advanced)

Edit `assets/css/variables.css`:

```css
:root {
    --pk-primary: #1a365d;
    --pk-primary-hover: #2a4a7f;
    --pk-secondary: #2b6cb0;
    --pk-accent: #00b5d8;
    /* ... more variables */
}
```

**Note:** CSS variables provide the most control but require CSS knowledge.

## Typography Customization

### Method 1: WordPress Customizer

1. Go to **Appearance → Customize → Typography**
2. Select font family and sizes
3. Changes apply globally

### Method 2: theme.json

Edit typography settings in `theme.json`:

```json
{
  "settings": {
    "typography": {
      "fontFamilies": [
        {
          "fontFamily": "'Inter', sans-serif",
          "slug": "inter",
          "name": "Inter"
        }
      ],
      "fontSizes": [
        {
          "name": "Small",
          "slug": "small",
          "size": "0.875rem"
        }
      ]
    }
  }
}
```

### Method 3: CSS Variables

Edit `assets/css/variables.css`:

```css
:root {
    --pk-font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
}
```

## Layout Customization

### Container Widths

Edit `assets/css/variables.css`:

```css
:root {
    --pk-container: 1280px;
    --pk-container-narrow: 720px;
    --pk-container-wide: 1440px;
}
```

### Spacing

Edit spacing variables in `assets/css/variables.css`:

```css
:root {
    --pk-space-1: 0.25rem;
    --pk-space-2: 0.5rem;
    --pk-space-4: 1rem;
    --pk-space-6: 1.5rem;
    --pk-space-8: 2rem;
    /* ... more spacing */
}
```

## Child Theme

For extensive customizations, create a child theme to preserve changes during theme updates.

### Creating a Child Theme

1. Create folder `wp-content/themes/paksa-it-solutions-child/`
2. Create `style.css`:

```css
/*
Theme Name: Paksa IT Solutions Child
Theme URI: https://paksa.com.pk
Description: Child theme for Paksa IT Solutions
Author: Paksa IT Solutions
Author URI: https://paksa.com.pk
Template: paksa-it-solutions
Version: 1.0.0
License: GNU General Public License v2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html
*/

/* Add your custom CSS below */
```

3. Create `functions.php`:

```php
<?php
/**
 * Paksa IT Solutions Child Theme Functions
 */

function paksa_child_enqueue_styles() {
    wp_enqueue_style(
        'paksa-child-style',
        get_stylesheet_directory_uri() . '/style.css',
        array('paksa-main'),
        wp_get_theme(get_template())->get('Version')
    );
}
add_action('wp_enqueue_scripts', 'paksa_child_enqueue_styles');
```

### Overriding Templates

Copy template files from parent theme to child theme and modify:

```
paksa-it-solutions-child/
├── style.css
├── functions.php
├── front-page.php          # Override homepage
├── single-paksa_product.php # Override product template
└── template-parts/
    └── home/
        └── hero.php        # Override hero section
```

### Overriding Functions

To override parent theme functions:

1. Copy the function from parent `functions.php`
2. Paste in child `functions.php`
3. Remove `add_action` or `add_filter` from parent
4. Add to child with same priority

**Example:**

```php
// In child theme functions.php
remove_action('wp_enqueue_scripts', 'paksa_enqueue_assets');

function paksa_child_enqueue_assets() {
    // Your custom enqueue logic
}
add_action('wp_enqueue_scripts', 'paksa_child_enqueue_assets');
```

## Custom Hooks

The theme provides several hooks for customization:

### `paksa_before_header`

Fires before the site header.

```php
add_action('paksa_before_header', function() {
    echo '<div class="top-bar">Custom top bar</div>';
});
```

### `paksa_after_header`

Fires after the site header.

```php
add_action('paksa_after_header', function() {
    echo '<div class="announcement-bar">Announcement</div>';
});
```

### `paksa_before_footer`

Fires before the site footer.

```php
add_action('paksa_before_footer', function() {
    echo '<div class="pre-footer">Custom content</div>';
});
```

### `paksa_after_footer`

Fires after the site footer.

```php
add_action('paksa_after_footer', function() {
    echo '<div class="copyright-extended">Extended copyright</div>';
});
```

## Adding Custom Sections

### Step 1: Create Template Part

Create `template-parts/home/custom-section.php`:

```php
<?php
/**
 * Custom Section Template Part
 */

$heading = get_theme_mod('paksa_custom_heading', 'Custom Section');
$description = get_theme_mod('paksa_custom_description', 'Description here');
?>

<section class="section section-alt">
    <div class="container">
        <div class="section-header">
            <h2><?php echo esc_html($heading); ?></h2>
            <p><?php echo esc_html($description); ?></p>
        </div>
        <!-- Your custom content -->
    </div>
</section>
```

### Step 2: Add to Homepage

Edit `front-page.php` and add:

```php
get_template_part('template-parts/home/custom-section');
```

### Step 3: Add Customizer Settings

Edit `inc/customizer.php`:

```php
$wp_customize->add_section('paksa_custom', array(
    'title' => __('Custom Section', 'paksa-it-solutions'),
    'panel' => 'paksa_homepage',
));

paksa_customizer_text($wp_customize, 'paksa_custom_heading', 'paksa_custom',
    __('Heading', 'paksa-it-solutions'),
    __('Custom Section', 'paksa-it-solutions')
);

paksa_customizer_textarea($wp_customize, 'paksa_custom_description', 'paksa_custom',
    __('Description', 'paksa-it-solutions'),
    __('Description here', 'paksa-it-solutions')
);
```

### Step 4: Add Styles

Add to appropriate CSS file or create new:

```css
.custom-section {
    padding: var(--pk-space-16) 0;
}
```

## Modifying Custom Post Types

### Adding New Custom Fields

Edit the appropriate meta file (e.g., `inc/product-meta.php`):

```php
register_post_meta('paksa_product', '_paksa_prod_custom_field', array(
    'single' => true,
    'type' => 'string',
    'sanitize_callback' => 'sanitize_text_field',
    'auth_callback' => function() {
        return current_user_can('edit_posts');
    },
    'show_in_rest' => true,
));
```

### Display Custom Field in Template

```php
$custom_value = get_post_meta(get_the_ID(), '_paksa_prod_custom_field', true);
if ($custom_value) {
    echo '<div class="custom-field">' . esc_html($custom_value) . '</div>';
}
```

## JavaScript Customization

### Adding Custom JavaScript

1. Create JS file in `assets/js/custom.js`
2. Enqueue in child theme `functions.php`:

```php
function paksa_child_enqueue_scripts() {
    wp_enqueue_script(
        'paksa-child-custom',
        get_stylesheet_directory_uri() . '/assets/js/custom.js',
        array('paksa-main'),
        wp_get_theme(get_template())->get('Version'),
        true
    );
}
add_action('wp_enqueue_scripts', 'paksa_child_enqueue_scripts');
```

### Modifying Existing JavaScript

Copy JS file from parent theme to child theme, modify, and enqueue:

```php
function paksa_child_replace_scripts() {
    wp_dequeue_script('paksa-main');
    wp_enqueue_script(
        'paksa-child-main',
        get_stylesheet_directory_uri() . '/assets/js/main.js',
        array(),
        wp_get_theme(get_template())->get('Version'),
        true
    );
}
add_action('wp_enqueue_scripts', 'paksa_child_replace_scripts', 20);
```

## CSS Customization

### Adding Custom CSS

### Method 1: WordPress Customizer

1. Go to **Appearance → Customize → Additional CSS**
2. Add your custom CSS
3. Changes apply immediately

### Method 2: Child Theme

Add to child theme `style.css`:

```css
/* Custom CSS */
.custom-element {
    background-color: #ff0000;
}
```

### Method 3: Separate CSS File

1. Create `assets/css/custom.css` in child theme
2. Enqueue in child theme `functions.php`:

```php
function paksa_child_enqueue_custom_css() {
    wp_enqueue_style(
        'paksa-child-custom',
        get_stylesheet_directory_uri() . '/assets/css/custom.css',
        array('paksa-main'),
        wp_get_theme(get_template())->get('Version')
    );
}
add_action('wp_enqueue_scripts', 'paksa_child_enqueue_custom_css');
```

## Best Practices

1. **Use Child Theme:** Always use child theme for customizations
2. **Backup First:** Backup before making changes
3. **Test Changes:** Test on staging environment first
4. **Use Hooks:** Prefer hooks over modifying core files
5. **Keep Organized:** Group related customizations
6. **Document Changes:** Comment your code
7. **Version Control:** Use git for tracking changes
8. **Performance:** Minimize added CSS/JS
9. **Security:** Sanitize all data
10. **Accessibility:** Maintain WCAG compliance

## Troubleshooting

### Changes Not Appearing

**Cause:** Browser cache  
**Solution:** Clear browser cache or use incognito mode

### Child Theme Not Working

**Cause:** Template field incorrect in style.css  
**Solution:** Ensure `Template: paksa-it-solutions` is correct

### Customizer Settings Not Saving

**Cause:** PHP error or permissions issue  
**Solution:** Check error logs and file permissions

### CSS Not Loading

**Cause:** File path incorrect  
**Solution:** Verify file paths in enqueue functions

### JavaScript Not Working

**Cause:** Dependency missing or error in JS  
**Solution:** Check browser console for errors
