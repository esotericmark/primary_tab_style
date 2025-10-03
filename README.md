# Primary Tab Style Module

## Description
This module restyles the primary tabs in Drupal 11 to have a fixed position at the bottom of the window and centers them. Primary tabs are the tab buttons on a Drupal node that allow users with permissions to edit and delete nodes, view the node, or view the node revisions.

## Features
- Positions primary tabs at the bottom of the browser window
- Centers the tabs horizontally
- Maintains all standard tab functionality
- Responsive design that works on different screen sizes
- Clean, modern styling with hover effects
- Enhanced compatibility with Barrio theme, Olivaro theme, and other popular Drupal themes
- Completely excludes admin pages at the server level to prevent any interference with administrative functionality
- Ensures content visibility with proper padding adjustments

## Installation
1. Place the module folder in your Drupal modules directory (usually `/modules/custom/`)
2. Navigate to Extend page in your Drupal admin interface
3. Find "Primary Tab Style" module and enable it
4. The styling will automatically apply to all frontend pages with primary tabs

Alternatively, you can install the module using Composer:
```
composer require custom/primary_tab_style
```

## How It Works
The module uses CSS to reposition the primary tabs:
- Uses `position: fixed` to fix the tabs to the bottom of the viewport
- Uses `text-align: center` and `display: inline-block` to center the tabs
- Adds padding to the body to prevent content overlap
- Provides hover effects and active state styling
- Automatically excludes admin pages by not attaching the CSS library at all (server-side exclusion)

## Customization
To customize the styling, you can modify the CSS file located at:
`/modules/custom/primary_tab_style/css/primary-tab-style.css`

## Requirements
- Drupal 11.x

## License
GPL-2.0-or-later

## Changelog
### Version 1.8
- Added composer.json file for Composer installation support
- Maintained all other fixes from previous versions

### Version 1.7
- Updated active tab styling for Bootstrap Barrio theme using visibility: hidden for li.active.nav-item
- Maintained all other fixes from previous versions

### Version 1.6
- Updated active tab styling to hide active tabs in Bootstrap Barrio theme
- Maintained all other fixes from previous versions

### Version 1.5
- Fixed display properties for all Olivaro theme elements to preserve table display where needed
- Separated display properties for block/ul elements (block) and container elements (table)
- Maintained all other fixes from previous versions

### Version 1.4
- Fixed display property for Olivaro theme's #block-olivero-primary-local-tasks element (set to table)
- Maintained all other fixes from previous versions

### Version 1.3
- Implemented server-side admin page exclusion by not attaching the CSS library to admin pages
- Simplified CSS by removing client-side admin page exclusion selectors
- Further enhanced documentation

### Version 1.2
- Added exclusion for admin pages to prevent interference with administrative functionality
- Fixed content visibility issues by properly applying body padding only to non-admin pages
- Further enhanced compatibility with Olivaro theme

### Version 1.1
- Improved compatibility with Olivaro theme by adding additional CSS selectors
- Optimized module implementation to reduce redundant library attachments
- Enhanced documentation
