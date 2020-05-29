# Alpha Release
## Features
* [x] Splash screen activity: wellcome launch screen
* [x] Explore activity: list featured categories
* [ ] Search activity: list of listings contained in one category
* [ ] Open listing from search result in browser

## Design
- Create an [adaptive icon](https://developer.android.com/guide/practices/ui_guidelines/icon_design_adaptive)
- Use a consistent style with [themes](https://developer.android.com/guide/topics/ui/look-and-feel/themes)

## Misc
* [ ] Unit tests
* [ ] UI tests
* [ ] Documentation

# Planned development
## Features
- Listing activity: display information for a given listing
- Filter search results
- Switch between market place and second hand
- Browse activity: browse via all categories
- Search filters
- Account login

## Design
- [Bottom navigation](https://material.io/develop/android/components/bottom-navigation/) bar
- Revamp landing page with less scrolling (hide small catagories, simplify names)
- [Dark mode](https://developer.android.com/guide/topics/ui/look-and-feel/darktheme)

## Optimisations
- Wrapper class for API requests
- Code rewrite with Retrofit
- Serialization
- Peform explore activity network operations during the splash screen on first launch