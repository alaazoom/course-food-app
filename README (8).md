# Food app UI, two screens

A course assignment: two screens of a food delivery app built in Flutter from a Figma design.

![Screens](mm6.jpg)

## Screens

- A home screen with a search bar, a category grid and a product grid
- A second screen on the same design system
- The product and category images live in `images/`; the layout uses a small set of helper widgets (`maAppBar`, `myGridView`) to keep the spacing consistent

## Note on sizes

The screens were built and checked on a fixed design size, so the measurements were adjusted to match the design rather than to scale on every device.

## Stack

Flutter, Dart. No state management and no backend; the data is local.

## Running it

    git clone https://github.com/alaazoom/course-food-app.git
    cd course-food-app
    flutter pub get
    flutter run
