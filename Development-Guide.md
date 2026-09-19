# Development Guide

## Overview

This guide covers development workflows, coding standards, and best practices for contributing to the Paksa IT Solutions WordPress theme.

## Development Environment

### Required Tools

- **WordPress:** 6.1+ (local installation)
- **PHP:** 7.4+ (8.1+ recommended)
- **Node.js:** 16+ (for asset building, if applicable)
- **Git:** For version control
- **Code Editor:** VS Code, PhpStorm, or similar
- **Browser:** Chrome/Firefox with DevTools

### Recommended Local Setup

#### Option 1: LocalWP (Recommended)

1. Download and install [LocalWP](https://localwp.com/)
2. Create a new WordPress site
3. Enable "SSH" in LocalWP settings
4. Clone theme into site's themes directory
5. Activate theme

#### Option 2: Docker

```bash
# Create docker-compose.yml
docker-compose up -d

# Access WordPress at http://localhost:8080
```

#### Option 3: XAMPP/WAMP

1. Install XAMPP/WAMP
2. Configure Apache and MySQL
3. Install WordPress in htdocs/www
4. Clone theme to wp-content/themes

## Project Setup

### Cloning the Repository

```bash
# Clone repository
git clone https://github.com/paksaitsolutions/Paksa-WP-Theme.git

# Navigate to theme directory
cd Paksa-WP-Theme/paksa-it-solutions

# Create development branch
git checkout -b feature/your-feature-name
```

### Installing Dependencies

If the theme uses npm for asset building:

```bash
cd paksa-it-solutions
npm install
```

### WordPress Configuration

1. **Enable Debug Mode**

Edit `wp-config.php`:

```php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);
```

2. **Configure Permalinks**

Go to **Settings → Permalinks** and select "Post name"

3. **Install Recommended Plugins**

- Advanced Custom Fields (ACF)
- Query Monitor (for development)

## Coding Standards

### PHP Standards

Follow [WordPress Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/):

#### Naming Conventions

- **Functions:** `snake_case` with theme prefix
  ```php
  function paksa_get_logo() {}
  ```

- **Classes:** `PascalCase` with theme prefix
  ```php
  class Paksa_Customizer {}
  ```

- **Variables:** `snake_case`
  ```php
  $post_id = get_the_ID();
  ```

- **Constants:** `UPPER_CASE` with theme prefix
  ```php
  define('PAKSA_THEME_VERSION', '1.0.0');
  ```

#### File Naming

- Template files: `kebab-case` (e.g., `front-page.php`)
- Include files: `kebab-case` (e.g., `enqueue.php`)
- CSS files: `kebab-case` (e.g., `main.css`)
- JS files: `kebab-case` (e.g., `main.js`)

#### Indentation

- Use **4 spaces** (no tabs)
- No trailing whitespace
- Files must end with single blank line

#### PHP Tags

- Opening tag: `<?php` (full tag)
- Closing tag: Omit in PHP-only files
- Short echo: `<?= $variable ?>` (in templates)

#### Spacing

```php
// Good
if ( condition ) {
    do_something();
}

// Bad
if(condition){
    do_something();
}
```

### CSS Standards

Follow [WordPress CSS Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/css/):

#### Naming Conventions

- Classes: `kebab-case` with theme prefix
  ```css
  .pk-container {}
  .pk-button {}
  ```

- IDs: `kebab-case` with theme prefix
  ```css
  #pk-header {}
  ```

- Variables: `kebab-case` with theme prefix
  ```css
  --pk-primary: #1a365d;
  ```

#### Formatting

- Use **2 spaces** for indentation
- Use lowercase hex colors
- Use shorthand properties when possible
- Group related properties

```css
/* Good */
.pk-button {
    background-color: var(--pk-primary);
    border: 2px solid var(--pk-primary);
    border-radius: var(--pk-radius-md);
    color: var(--pk-text-inverse);
    padding: var(--pk-space-3) var(--pk-space-6);
}

/* Bad */
.pk-button {
    background-color: #1A365D;
    border: 2px solid #1A365D;
    border-radius: 8px;
    color: #FFFFFF;
    padding: 0.75rem 1.5rem;
}
```

### JavaScript Standards

Follow [WordPress JavaScript Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/javascript/):

#### Naming Conventions

- Functions: `camelCase`
  ```javascript
  function paksaInitMobileNav() {}
  ```

- Variables: `camelCase`
  ```javascript
  const mobileNav = document.querySelector('.mobile-nav');
  ```

- Constants: `UPPER_SNAKE_CASE`
  ```javascript
  const PAKSA_BREAKPOINT = 1024;
  ```

#### Formatting

- Use **2 spaces** for indentation
- Use single quotes for strings
- Use semicolons
- Use const/let (no var)

```javascript
// Good
const paksaInitMobileNav = () => {
    const toggle = document.querySelector('.menu-toggle');
    const nav = document.querySelector('.mobile-nav');
    
    toggle.addEventListener('click', () => {
        nav.classList.toggle('is-open');
    });
};

// Bad
function paksa_init_mobile_nav(){
    var toggle = document.querySelector('.menu-toggle')
    var nav = document.querySelector('.mobile-nav')
    
    toggle.addEventListener('click', function(){
        nav.classList.toggle('is-open')
    })
}
```

## File Structure Guidelines

### Adding New Features

1. **New PHP Function**
   - Add to appropriate file in `inc/`
   - Follow naming conventions
   - Add PHPDoc comments
   - Hook to appropriate action/filter

2. **New Template Part**
   - Add to appropriate subdirectory in `template-parts/`
   - Use descriptive naming
   - Include PHPDoc comment

3. **New CSS**
   - Add to appropriate CSS file in `assets/css/`
   - Use CSS variables
   - Follow BEM or utility-first approach

4. **New JavaScript**
   - Add to appropriate JS file in `assets/js/`
   - Use event delegation
   - Handle errors gracefully

### File Organization

```
inc/
├── core/              # Core functionality (setup, hooks)
├── post-types/        # CPT registrations
├── meta/              # Custom field definitions
├── template/          # Template functions and tags
└── integrations/      # Third-party integrations
```

## Development Workflow

### Git Workflow

#### Branch Strategy

- `main` - Production-ready code
- `develop` - Integration branch
- `feature/*` - New features
- `bugfix/*` - Bug fixes
- `hotfix/*` - Critical production fixes

#### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add hero section animation
fix: resolve mobile navigation z-index issue
docs: update installation guide
style: format CSS according to standards
refactor: simplify customizer registration
test: add unit tests for template functions
chore: update dependencies
```

#### Pull Request Process

1. Create feature branch from `develop`
2. Make changes and commit
3. Push to remote
4. Create pull request to `develop`
5. Request review
6. Address feedback
7. Merge after approval

### Testing

#### Manual Testing Checklist

- [ ] Theme activates without errors
- [ ] Homepage displays correctly
- [ ] All sections render properly
- [ ] Navigation works on all devices
- [ ] Custom post types function correctly
- [ ] Forms submit properly
- [ ] Images load and display
- [ ] CSS loads on all pages
- [ ] JavaScript functions work
- [ ] No console errors
- [ ] Cross-browser compatibility
- [ ] Mobile responsiveness
- [ ] Accessibility (keyboard navigation, screen readers)

#### Browser Testing

Test in:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

#### Device Testing

Test on:
- Desktop (1920×1080)
- Laptop (1366×768)
- Tablet (768×1024)
- Mobile (375×667)

### Debugging

#### Enable WordPress Debug

```php
// wp-config.php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);
```

#### Use Query Monitor Plugin

Install [Query Monitor](https://wordpress.org/plugins/query-monitor/) for:
- Database queries
- HTTP requests
- PHP errors
- Hooks and filters
- Conditionals

#### Browser DevTools

Use for:
- Console errors
- Network requests
- Element inspection
- Performance profiling
- Responsive design mode

## JavaScript Development

### Vanilla JS Guidelines

The theme uses vanilla JavaScript (no jQuery).

#### Event Delegation

```javascript
// Good - Event delegation
document.addEventListener('click', (e) => {
    if (e.target.matches('.menu-toggle')) {
        toggleMobileNav();
    }
});

// Bad - Direct attachment
document.querySelector('.menu-toggle').addEventListener('click', toggleMobileNav);
```

#### DOM Ready

```javascript
document.addEventListener('DOMContentLoaded', () => {
    paksaInitMobileNav();
    paksaInitAnimations();
});
```

#### Module Pattern

```javascript
const PaksaMobileNav = (() => {
    const toggle = document.querySelector('.menu-toggle');
    const nav = document.querySelector('.mobile-nav');
    
    const init = () => {
        if (toggle && nav) {
            toggle.addEventListener('click', toggleNav);
        }
    };
    
    const toggleNav = () => {
        nav.classList.toggle('is-open');
        toggle.setAttribute('aria-expanded', nav.classList.contains('is-open'));
    };
    
    return { init };
})();

document.addEventListener('DOMContentLoaded', PaksaMobileNav.init);
```

## CSS Development

### CSS Variables

Use CSS variables for design tokens:

```css
:root {
    --pk-primary: #1a365d;
    --pk-spacing-md: 1rem;
    --pk-radius-md: 8px;
}

.button {
    background-color: var(--pk-primary);
    padding: var(--pk-spacing-md);
    border-radius: var(--pk-radius-md);
}
```

### Responsive Design

Use mobile-first approach:

```css
/* Mobile first */
.container {
    padding: 0 var(--pk-space-4);
}

@media (min-width: 768px) {
    .container {
        padding: 0 var(--pk-space-6);
    }
}

@media (min-width: 1024px) {
    .container {
        padding: 0 var(--pk-space-8);
    }
}
```

### Performance

- Minimize CSS file size
- Use efficient selectors
- Avoid !important
- Use shorthand properties
- Group media queries

## PHP Development

### Security

#### Data Sanitization

```php
// Text input
$text = sanitize_text_field($_POST['text']);

// Textarea
$textarea = sanitize_textarea_field($_POST['textarea']);

// HTML
$html = wp_kses_post($content);

// URLs
$url = esc_url($url);

// Attributes
$attr = esc_attr($attribute);
```

#### Data Escaping

```php
// HTML output
echo esc_html($text);

// Attribute output
echo esc_attr($attribute);

// URL output
echo esc_url($url);

// JavaScript output
echo esc_js($javascript);
```

#### Nonces

```php
// Create nonce
$nonce = wp_create_nonce('paksa_action');

// Verify nonce
if (!wp_verify_nonce($_POST['nonce'], 'paksa_action')) {
    wp_die('Security check failed');
}
```

### Performance

- Use `WP_Query` instead of `query_posts`
- Limit post queries with `posts_per_page`
- Use transients for expensive operations
- Optimize database queries
- Use object caching

#### Example: Optimized Query

```php
// Good - Optimized
$args = array(
    'post_type' => 'paksa_product',
    'posts_per_page' => 10,
    'no_found_rows' => true, // Skip counting
    'update_post_meta_cache' => false,
    'update_post_term_cache' => false,
);
$products = new WP_Query($args);

// Bad - Unoptimized
$products = query_posts('post_type=paksa_product&posts_per_page=-1');
```

## Documentation

### PHPDoc Comments

```php
/**
 * Get theme logo with fallback.
 *
 * @param array $args Logo arguments.
 * @return string Logo HTML.
 */
function paksa_get_logo($args = array()) {
    // Function code
}
```

### Inline Comments

```php
// Check if custom logo exists
if (has_custom_logo()) {
    $logo = get_custom_logo();
}

// Fallback to text logo
else {
    $logo = '<span class="site-logo-text">' . get_bloginfo('name') . '</span>';
}
```

### README Updates

Update README.md when:
- Adding new features
- Changing requirements
- Modifying installation process
- Updating version number

## Testing

### Unit Testing

If using PHPUnit:

```bash
# Install PHPUnit
composer require --dev phpunit/phpunit

# Run tests
vendor/bin/phpunit
```

### Integration Testing

Test theme integration with:
- WordPress core updates
- Popular plugins
- Different PHP versions
- Different browsers

## Deployment

### Pre-Deployment Checklist

- [ ] All features tested
- [ ] No console errors
- [ ] Performance optimized
- [ ] Accessibility verified
- [ ] Security reviewed
- [ ] Documentation updated
- [ ] Version number incremented
- [ ] Changelog updated

### Deployment Process

1. **Staging Deployment**
   - Deploy to staging environment
   - Run full test suite
   - Get stakeholder approval

2. **Production Deployment**
   - Backup production site
   - Deploy theme files
   - Flush rewrite rules
   - Clear all caches
   - Monitor for errors

3. **Post-Deployment**
   - Verify functionality
   - Check performance
   - Monitor error logs
   - Gather user feedback

## Troubleshooting

### Common Issues

#### White Screen of Death

**Cause:** PHP fatal error  
**Solution:** Check error logs, enable WP_DEBUG

#### Styles Not Loading

**Cause:** Incorrect enqueue paths  
**Solution:** Verify file paths in enqueue.php

#### Custom Post Types 404

**Cause:** Rewrite rules not flushed  
**Solution:** Visit Settings → Permalinks

#### JavaScript Not Working

**Cause:** jQuery dependency or syntax error  
**Solution:** Check console, verify dependencies

## Resources

### Documentation

- [WordPress Developer Resources](https://developer.wordpress.org/)
- [WordPress Codex](https://codex.wordpress.org/)
- [WordPress Theme Handbook](https://developer.wordpress.org/themes/)
- [WordPress Plugin Handbook](https://developer.wordpress.org/plugins/)

### Tools

- [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards)
- [PHP CS Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer)
- [ESLint](https://eslint.org/)
- [Stylelint](https://stylelint.io/)
- [Prettier](https://prettier.io/)

### Communities

- [WordPress Stack Exchange](https://wordpress.stackexchange.com/)
- [WordPress.org Forums](https://wordpress.org/support/)
- [WordPress Slack](https://make.wordpress.org/chat/)
