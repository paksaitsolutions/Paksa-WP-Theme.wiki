# Installation & Setup

## Requirements

- **WordPress:** 6.1 or higher
- **PHP:** 7.4 or higher (8.1+ recommended)
- **MySQL:** 5.7+ or MariaDB 10.3+
- **Memory:** 128MB minimum (256MB recommended)
- **Recommended Plugin:** [ACF (Advanced Custom Fields)](https://www.advancedcustomfields.com/)

## Installation Methods

### Method 1: Manual Installation

1. **Download the Theme**
   ```bash
   git clone https://github.com/paksaitsolutions/Paksa-WP-Theme.git
   ```

2. **Upload to WordPress**
   - Copy the `paksa-it-solutions/` folder to your WordPress installation:
   ```
   wp-content/themes/paksa-it-solutions/
   ```

3. **Activate the Theme**
   - Log in to WordPress admin
   - Navigate to **Appearance → Themes**
   - Find "Paksa IT Solutions" and click **Activate**

4. **Install Recommended Plugins**
   - Go to **Plugins → Add New**
   - Search for "Advanced Custom Fields"
   - Install and activate

### Method 2: WordPress Admin Upload

1. **Create a ZIP file**
   ```bash
   # From the theme directory
   cd paksa-it-solutions
   zip -r ../paksa-it-solutions.zip .
   ```

2. **Upload via WordPress**
   - Go to **Appearance → Themes → Add New**
   - Click **Upload Theme**
   - Select the ZIP file
   - Click **Install Now**
   - Activate the theme

### Method 3: WP-CLI

```bash
# Install theme
wp theme install https://github.com/paksaitsolutions/Paksa-WP-Theme/archive/refs/heads/main.zip --activate

# Or from local directory
wp theme install ../paksa-it-solutions --activate
```

## Local Development Setup

### Option 1: LocalWP (Recommended)

1. Download and install [LocalWP](https://localwp.com/)
2. Create a new WordPress site
3. Copy the theme folder to the site's themes directory
4. Activate the theme
5. Visit the site to see it in action

**Advantages:**
- One-click WordPress installation
- Built-in PHP, MySQL, Apache
- Easy site management
- Free and cross-platform

### Option 2: XAMPP

1. Install [XAMPP](https://www.apachefriends.org/)
2. Start Apache and MySQL services
3. Download WordPress from wordpress.org
4. Extract to `htdocs/wordpress/`
5. Create MySQL database via phpMyAdmin
6. Run WordPress installer at `http://localhost/wordpress/`
7. Copy theme to `wp-content/themes/`
8. Activate theme

### Option 3: Docker

Create a `docker-compose.yml` file:

```yaml
version: '3.8'
services:
  wordpress:
    image: wordpress:latest
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - ./wordpress:/var/www/html
      - ./paksa-it-solutions:/var/www/html/wp-content/themes/paksa-it-solutions
  db:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
```

Run:
```bash
docker-compose up -d
```

## Post-Installation Setup

### 1. Configure Permalinks

1. Go to **Settings → Permalinks**
2. Select "Post name" structure
3. Click **Save Changes**

This is required for custom post type URLs to work properly.

### 2. Set Up Navigation Menus

1. Go to **Appearance → Menus**
2. Create a new menu named "Primary Menu"
3. Add pages to the menu
4. Check "Primary Menu" location
5. Save menu

### 3. Configure Homepage Sections

1. Go to **Appearance → Customize**
2. Navigate to the "Homepage" panel
3. Configure each section (Hero, Trust Strip, Capabilities, etc.)
4. Click **Publish** to save changes

### 4. Add Sample Content

#### Create Products

1. Go to **Products → Add New**
2. Enter product title and description
3. Set featured image
4. Select product category
5. Add custom fields (tagline, badge, etc.)
6. Publish

#### Create Services

1. Go to **Services → Add New**
2. Enter service title and description
3. Set featured image
4. Select service category
5. Add custom fields
6. Publish

#### Create Pages

1. Go to **Pages → Add New**
2. Create pages: About, Contact, Products, Services
3. Assign appropriate page templates from Page Attributes
4. Publish

### 5. Configure Site Identity

1. Go to **Settings → General**
2. Set site title and tagline
3. Go to **Appearance → Customize → Site Identity**
4. Upload site logo
5. Set site icon (favicon)
6. Publish

## Troubleshooting Installation Issues

### Theme Not Appearing in Themes List

**Cause:** Incorrect folder structure  
**Solution:** Ensure the theme is in `wp-content/themes/paksa-it-solutions/` with `style.css` in the root

### Custom Post Types Not Working

**Cause:** Permalinks not flushed  
**Solution:** Go to **Settings → Permalinks** and click **Save Changes**

### Styles Not Loading

**Cause:** Asset paths incorrect  
**Solution:** Check that `assets/` folder exists and contains CSS/JS files

### 404 Errors on Custom Post Types

**Cause:** Rewrite rules not flushed  
**Solution:** Deactivate and reactivate the theme, or visit Settings → Permalinks

## Upgrade Instructions

### From Previous Version

1. Backup your current theme and database
2. Download the new version
3. Replace all theme files except `wp-content/uploads/`
4. Clear browser cache
5. Test thoroughly

### Via Git

```bash
cd wp-content/themes/paksa-it-solutions
git pull origin main
```

## Uninstallation

1. Go to **Appearance → Themes**
2. Activate a different theme
3. Delete "Paksa IT Solutions" theme
4. Optionally remove custom post type data via database or plugin

**Note:** Deleting the theme does not remove content (posts, pages, products, services).
