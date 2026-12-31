# Food app UI, two screens

A course assignment: two screens of a food delivery app built in Flutter from a Figma design.

| Home | Cart and checkout |
| :---: | :---: |
| <img src="screenshots/home.png" width="240"/> | <img src="screenshots/cart.png" width="240"/> |

## Screens

- Home: a search bar, a popular food grid and a recommended row
- A cart and checkout screen: cart items, delivery address, order review and a pay button
- The product and category images live in `images/`; the layout uses a small set of helper widgets (`maAppBar`, `myGridView`) to keep the spacing consistent

## Note on sizes

The screens were built and checked on the design's own screen size, so the measurements are fixed to the design rather than scaling on every device.

## Stack

Flutter, Dart. No state management and no backend; the data is local.

## Running it

    git clone https://github.com/alaazoom/course-food-app.git
    cd course-food-app
    flutter pub get
    flutter run
