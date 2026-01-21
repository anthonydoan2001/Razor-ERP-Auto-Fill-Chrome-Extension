# Razor ERP Auto-Fill Chrome Extension

A Chrome extension that automates form filling for Razor ERP asset audit forms, reducing repetitive data entry.

## Features

- **Keyboard Shortcut**: Press `Ctrl+Shift+F` to instantly fill forms with saved templates
- **Preset Templates**: Quick-fill buttons for common scenarios (Grade D/F, with/without HDD)
- **Custom Templates**: Build and save your own form templates
- **Smart Field Detection**: Automatically handles autocomplete fields and dropdowns
- **Device Detection**: Adapts templates based on laptop vs desktop


## Tech Stack

- JavaScript
- Chrome Extension Manifest V3
- Chrome Storage API
- Chrome Scripting API

## Project Structure

```
├── manifest.json      # Extension configuration
├── popup.html         # Extension popup UI
├── popup.js           # Popup logic and form handling
└── background.js      # Keyboard shortcut handler
```
