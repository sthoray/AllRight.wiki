# Alpha Release
## Features
- Splash screen activity
- Explore activity
- Search activity
- Open listing from search result in browser

## Design
- Use an [adaptive icon](https://developer.android.com/guide/practices/ui_guidelines/icon_design_adaptive)
- Use a consistent style with [themes](https://developer.android.com/guide/topics/ui/look-and-feel/themes)

## Misc
* [ ] Unit tests
* [x] UI tests
* [ ] Documentation

# Planned development
## Features
- Listing activity
- Search filters
- Switch between market place and second hand
- Browse activity
- Account login

## Design
- [Bottom navigation](https://material.io/develop/android/components/bottom-navigation/) bar
- [Dark mode](https://developer.android.com/guide/topics/ui/look-and-feel/darktheme)
- Revamp landing page layout
- Revamp search layout

## Optimisations
- Wrapper class for API requests: Remove common duplication and make testing easier
- Code rewrite with Retrofit
- Serialization
- Peform explore activity network operations during the splash screen on first launch