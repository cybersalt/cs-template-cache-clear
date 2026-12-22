# Changelog

All notable changes to CS Style Cache Clear (called Cybersalt Template Cache Clear up to 1.0.0).

## 1.0.1 (2026-12-22)

### 🔧 Improvements
- **New name**: the plugin is now called **CS Style Cache Clear** (it was Cybersalt Template Cache Clear). Nothing else about it moves: your settings stay, and updates arrive as before.
- The settings page mentions Joomla's other cache (Global Configuration), which this plugin leaves alone.
- When the page cache can't be emptied, that is written to Joomla's log.
- The installer refuses Joomla versions older than 5.0, where the plugin can't work.

### 🐛 Bug Fixes
- **A switch that is off stays off**: saving a style from the front-end Template Settings screen, or through the Web Services API without sending the switch, turned **Clear cache on save** back on.
- A new style that is created as the default through the Web Services API empties the cache.
- Making a style the default with several styles ticked follows the switch of the style that becomes the default.
- A script that saves several styles in one go clears the cache for each of them.
- The card after installing shows "Save & Close" correctly.

## 1.0.0 (2026-12-03)

### 🚀 New
- **Clear cache on save**: empties Joomla's page cache when a site template style is saved (Save and Save & Close), so visitors see the change on their next page load.
- **Default style changes**: also empties it when a style is made the default, or a language default is removed, in Site Template Styles.
- **Per-style switch**: a **Cache** tab with a **Clear cache on save** switch (on by default) on every site template style. A template can declare its own `clearcacheonsave` field instead.
- **Message after clearing** (can be turned off), shown when the System - Page Cache plugin is on.
- Covers saves made through the Web Services API and the front-end Template Settings screen.
- **17 languages**: English plus Czech, Dutch, French, German, Greek, Italian, Japanese, Norwegian (Bokmål and Nynorsk), Polish, Portuguese (Brazil), Russian, Simplified Chinese, Spanish, Swedish and Turkish.
- **Updates through Joomla**: update server and Changelog button served by Release Manager on cybersalt.com.

### 🔒 Security
- Security review before release: no issues found. The plugin only acts after Joomla's own permission and token checks, the added switch only stores 0 or 1, and all database queries use bound integers.

### 📦 Build
- `build.ps1` builds the package with 7-Zip and writes the integrity file list.
- Shipped-file integrity check on the settings page.
- Switches itself on at first install, with a post-install card linking to Site Template Styles and the plugin settings.
