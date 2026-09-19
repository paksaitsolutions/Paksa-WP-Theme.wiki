# Troubleshooting

## Overview

This guide covers common issues, their causes, and solutions for the Paksa IT Solutions WordPress theme.

## Installation Issues

### Theme Not Appearing in Admin

**Symptoms:**
- Theme doesn't show in Appearance → Themes
- "Broken theme" message appears

**Causes:**
1. Incorrect folder structure
2. Missing `style.css` file
3. Invalid theme header in `style.css`
4. File permission issues

**Solutions:**

1. **Check folder structure:**
   ```
   wp-content/themes/paksa-it-solutions/
   ├── style.css
   ├── functions.php
   └── [other theme files]
   ```

2. **Verify style.css header:**
   ```php
   /*
   * Theme Name: Paksa IT Solutions
   * Theme URI: https://paksa.com.pk
   * Description: A custom enterprise technology WordPress theme
   * Author: Paksa IT Solutions
   * Version: 1.0.0
   */
   ```

3. **Check file permissions:**
   ```bash
   # Directories should be 755
   chmod 755 wp-content/themes/paksa-it-solutions
   
   # Files should be 644
   chmod 644 wp-content/themes/paksa-it-solutions/*.php
   ```

### White Screen of Death

**Symptoms:**
- Blank white screen
- No error messages displayed

**Causes:**
1. PHP fatal error
2. Memory limit exceeded
3. Syntax error in PHP
4. Plugin conflict

**Solutions:**

1. **Enable debug mode in wp-config.php:**
   ```php
   define('WP_DEBUG', true);
   define('WP_DEBUG_LOG', true);
   define('WP_DEBUG_DISPLAY', true);
   ```

2. **Check error log:**
   ```bash
   tail -f wp-content/debug.log
   ```

3. **Increase memory limit:**
   ```php
   define('WP_MEMORY_LIMIT', '256M');
   ```

4. **Disable plugins:**
   - Rename `wp-content/plugins` to `plugins-disabled`
   - Check if theme loads
   - Re-enable plugins one by one

### Styles Not Loading

**Symptoms:**
- Unstyled content
- Broken layout
- Missing CSS

**Causes:**
1. Incorrect asset paths in enqueue.php
2. Missing CSS files
3. File permission issues
4. Caching issues

**Solutions:**

1. **Check enqueue.php paths:**
   ```php
   // Correct
   PAKSA_THEME_URI . '/assets/css/main.css'
   
   // Incorrect
   get_template_directory_uri() . '/css/main.css'
   ```

2. **Verify CSS files exist:**
   ```bash
   ls -la assets/css/
   ```

3. **Clear browser cache**
4. **Clear WordPress cache** (if using caching plugin)
5. **Check browser console for 404 errors**

### JavaScript Not Working

**Symptoms:**
- Interactive features not working
- Console errors
- Mobile menu not opening

**Causes:**
1. JavaScript errors
2. jQuery dependency issues
3. Missing JS files
4. Incorrect enqueue order

**Solutions:**

1. **Check browser console:**
   - Open DevTools (F12)
   - Check Console tab for errors
   - Note error messages

2. **Verify JS files exist:**
   ```bash
   ls -la assets/js/
   ```

3. **Check enqueue order in enqueue.php:**
   ```php
   // Load dependencies first
   wp_enqueue_script('paksa-main', ...);
   
   // Then dependent scripts
   wp_enqueue_script('paksa-mobile-nav', ..., array('paksa-main'));
   ```

4. **Test without other plugins:**
   - Disable all plugins
   - Test JavaScript functionality
   - Re-enable plugins one by one

## Custom Post Type Issues

### 404 Errors on CPT Pages

**Symptoms:**
- Products/Services pages return 404
- Archive pages not found
- Single pages not found

**Causes:**
1. Rewrite rules not flushed
2. Permalink structure incorrect
3. CPT not registered properly
4. Conflict with other plugins

**Solutions:**

1. **Flush rewrite rules:**
   - Go to Settings → Permalinks
   - Click "Save Changes"
   
   Or via code:
   ```php
   flush_rewrite_rules();
   ```

2. **Check permalink structure:**
   - Go to Settings → Permalinks
   - Select "Post name"
   - Save changes

3. **Verify CPT registration:**
   ```php
   // Check if CPT is registered
   $post_type = get_post_type_object('paksa_product');
   var_dump($post_type);
   ```

4. **Deactivate conflicting plugins:**
   - SEO plugins
   - Custom post type plugins
   - Caching plugins

### Custom Fields Not Saving

**Symptoms:**
- Custom meta fields not saving
- Values not displaying
- Meta boxes not appearing

**Causes:**
1. Meta not registered
2. Nonce missing
3. Capability issues
4. Database errors

**Solutions:**

1. **Verify meta registration:**
   ```php
   register_post_meta('paksa_product', '_paksa_prod_tagline', array(
       'single' => true,
       'type' => 'string',
       'sanitize_callback' => 'sanitize_text_field',
       'auth_callback' => function() {
           return current_user_can('edit_posts');
       },
       'show_in_rest' => true,
   ));
   ```

2. **Check user capabilities:**
   - Ensure user has `edit_posts` capability
   - Check user role

3. **Check database:**
   ```sql
   SELECT * FROM wp_postmeta 
   WHERE post_id = [POST_ID] 
   AND meta_key = '_paksa_prod_tagline';
   ```

4. **Enable debug mode** to see errors

### CPT Archive Not Showing

**Symptoms:**
- Archive page blank
- No posts displayed
- Wrong template used

**Causes:**
1. Template file missing
2. Query issues
3. No posts in CPT
4. Template hierarchy issue

**Solutions:**

1. **Verify template file exists:**
   ```bash
   ls -la archive-paksa_product.php
   ```

2. **Check if posts exist:**
   ```php
   $products = get_posts(array(
       'post_type' => 'paksa_product',
       'posts_per_page' => -1
   ));
   var_dump(count($products));
   ```

3. **Check template hierarchy:**
   - Install Query Monitor plugin
   - Check which template is being used
   - Verify correct template is selected

4. **Check has_archive setting:**
   ```php
   register_post_type('paksa_product', array(
       'has_archive' => 'solutions',
       // ...
   ));
   ```

## Customizer Issues

### Settings Not Saving

**Symptoms:**
- Customizer changes not persisting
- Values revert to defaults
- "Publish" button not working

**Causes:**
1. JavaScript errors
2. AJAX issues
3. Database write permissions
4. Theme mod storage issues

**Solutions:**

1. **Check browser console for errors:**
   - Open DevTools
   - Check Console tab
   - Look for JavaScript errors

2. **Check database permissions:**
   ```bash
   # MySQL user should have INSERT, UPDATE permissions
   ```

3. **Clear transients:**
   ```php
   // In wp-config.php temporarily
   define('WP_DEBUG', true);
   
   // Or via code
   delete_transient('theme_mods_paksa-it-solutions');
   ```

4. **Test with default theme:**
   - Switch to Twenty Twenty-Four
   - Test Customizer
   - If works, issue is with theme

### Customizer Sections Not Appearing

**Symptoms:**
- Customizer panels missing
- Sections not showing
- Controls not visible

**Causes:**
1. Hook not firing
2. Priority issues
3. Conditional logic
4. PHP errors

**Solutions:**

1. **Check hook registration:**
   ```php
   add_action('customize_register', 'paksa_customizer_register');
   ```

2. **Verify function exists:**
   ```php
   if (function_exists('paksa_customizer_register')) {
       add_action('customize_register', 'paksa_customizer_register');
   }
   ```

3. **Check for PHP errors:**
   - Enable debug mode
   - Check error log

4. **Test with minimal code:**
   ```php
   function test_customizer($wp_customize) {
       $wp_customize->add_section('test', array(
           'title' => 'Test Section'
       ));
   }
   add_action('customize_register', 'test_customizer');
   ```

## Performance Issues

### Slow Page Load

**Symptoms:**
- Page load time > 3 seconds
- Low Google PageSpeed score
- Large Time to First Byte (TTFB)

**Causes:**
1. Large images
2. Too many HTTP requests
3. Unoptimized CSS/JS
4. Server issues
5. Database queries

**Solutions:**

1. **Optimize images:**
   - Compress images before upload
   - Use WebP format
   - Implement lazy loading (theme has this built-in)

2. **Minimize HTTP requests:**
   - Combine CSS/JS files
   - Use CSS sprites for icons
   - Remove unused plugins

3. **Enable caching:**
   - Install caching plugin (W3 Total Cache, WP Super Cache)
   - Configure browser caching
   - Enable GZIP compression

4. **Optimize database:**
   - Clean post revisions
   - Optimize database tables
   - Use object caching

5. **Use CDN:**
   - Serve static assets via CDN
   - Use Cloudflare or similar

### High Memory Usage

**Symptoms:**
- Memory limit errors
- Slow performance
- Server crashes

**Causes:**
1. Unoptimized queries
2. Large loops
3. Memory leaks
4. Insufficient PHP memory limit

**Solutions:**

1. **Increase memory limit:**
   ```php
   define('WP_MEMORY_LIMIT', '256M');
   ```

2. **Optimize queries:**
   ```php
   // Bad - Queries all posts
   $posts = get_posts('posts_per_page=-1');
   
   // Good - Limits posts
   $posts = get_posts('posts_per_page=10');
   ```

3. **Use transients for expensive operations:**
   ```php
   $data = get_transient('expensive_data');
   if (false === $data) {
       $data = expensive_function();
       set_transient('expensive_data', $data, HOUR_IN_SECONDS);
   }
   ```

4. **Profile memory usage:**
   ```php
   echo memory_get_usage();
   echo memory_get_peak_usage();
   ```

## Security Issues

### Security Warnings

**Symptoms:**
- Browser security warnings
- Mixed content errors
- Security headers missing

**Causes:**
1. HTTP instead of HTTPS
2. Mixed content (HTTP resources on HTTPS page)
3. Missing security headers
4. Outdated software

**Solutions:**

1. **Enable HTTPS:**
   - Install SSL certificate
   - Update site URL to HTTPS
   - Force HTTPS in wp-config.php:
   ```php
   define('FORCE_SSL_ADMIN', true);
   ```

2. **Fix mixed content:**
   - Use HTTPS for all resources
   - Update hardcoded URLs
   - Use relative URLs

3. **Verify security headers:**
   ```bash
   curl -I https://yoursite.com
   ```

4. **Keep software updated:**
   - WordPress core
   - Theme
   - Plugins
   - PHP version

### Malware Infection

**Symptoms:**
- Redirects to malicious sites
- Strange code in files
- Admin account created

**Solutions:**

1. **Scan for malware:**
   - Use Wordfence plugin
   - Use Sucuri SiteCheck
   - Scan files manually

2. **Restore from backup:**
   - Restore from clean backup
   - Change all passwords
   - Update secret keys

3. **Hardening:**
   - Remove unused plugins/themes
   - Update everything
   - Implement security measures

## Accessibility Issues

### Keyboard Navigation Not Working

**Symptoms:**
- Can't navigate with keyboard
- No focus indicators
- Tab order incorrect

**Causes:**
1. Missing tabindex
2. Hidden focus styles
3. JavaScript interference
4. ARIA issues

**Solutions:**

1. **Add focus indicators:**
   ```css
   a:focus,
   button:focus {
       outline: 3px solid var(--pk-accent);
       outline-offset: 2px;
   }
   ```

2. **Check tab order:**
   - Ensure logical tab order
   - Use tabindex correctly
   - Test with keyboard only

3. **Verify ARIA labels:**
   ```html
   <button aria-label="Close menu">×</button>
   ```

4. **Test with screen reader:**
   - Use NVDA (Windows)
   - Use VoiceOver (Mac)
   - Test all interactive elements

## Browser Compatibility Issues

### Not Working in IE11

**Symptoms:**
- Layout broken in IE11
- JavaScript errors
- CSS not applying

**Causes:**
1. ES6+ JavaScript
2. CSS Grid/Flexbox
3. CSS custom properties
4. Missing polyfills

**Solutions:**

1. **Add polyfills:**
   ```html
   <script src="https://cdn.polyfill.io/v3/polyfill.min.js"></script>
   ```

2. **Use CSS fallbacks:**
   ```css
   .container {
       display: flex;
       display: -ms-flexbox; /* IE10 */
   }
   ```

3. **Transpile JavaScript:**
   - Use Babel
   - Target ES5
   - Include transpiled JS

4. **Consider dropping IE11 support:**
   - Theme may not support IE11
   - Document browser support

## Debugging Tools

### WordPress Debug Mode

Enable in wp-config.php:

```php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);
```

### Query Monitor Plugin

Install [Query Monitor](https://wordpress.org/plugins/query-monitor/) for:
- Database queries
- HTTP requests
- PHP errors
- Hooks and filters
- Conditionals

### Browser DevTools

Use for:
- Console errors
- Network requests
- Element inspection
- Performance profiling
- Responsive design mode

### WP-CLI

```bash
# Check theme status
wp theme status paksa-it-solutions

# Check for errors
wp theme verify-checksums paksa-it-solutions

# Flush rewrite rules
wp rewrite flush

# Transient cleanup
wp transient delete --all
```

## Getting Help

### Resources

1. **WordPress Codex:** https://codex.wordpress.org/
2. **WordPress Stack Exchange:** https://wordpress.stackexchange.com/
3. **WordPress.org Forums:** https://wordpress.org/support/
4. **Theme Documentation:** Check docs folder

### Support Information

**Paksa IT Solutions**
- Email: info@paksa.com.pk
- Phone: +92 305 7772572
- Website: https://paksa.com.pk

### When Asking for Help

Include:
1. WordPress version
2. PHP version
3. Theme version
4. Exact error messages
5. Steps to reproduce
6. Browser and version
7. Active plugins
8. Child theme status

### Common Debugging Steps

1. **Enable debug mode**
2. **Switch to default theme**
3. **Disable all plugins**
4. **Clear all caches**
5. **Check error logs**
6. **Test in different browser**
7. **Test on different device**
8. **Check file permissions**
9. **Verify database connection**
10. **Review recent changes**
