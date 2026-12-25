<img src=".github/banner.jpg" alt="Footesh Store as a shoe box label: six pairs, $80 to $150, for men, women and kids" width="100%">

# Footesh Store

| | |
|---|---|
| **What's in the box** | A shoe store app UI in Flutter |
| **Pairs** | 6, from $ 80 to $ 150 |
| **Colours** | `#232931` `#0CE149` `#FFFFFF` `#393E46` |
| **Screens** | Onboarding, login, register, home, shoe details |
| **Data** | Sample data in the app, no backend |

<img src="./assets/screenshot2.png" alt="Onboarding: most famous brand already here" width="250"> <img src="./assets/screenshot4.png" alt="Login form" width="250"> <img src="./assets/screenshot6.png" alt="Home with special offers and popular shoes" width="250">

## On the shelf

| Shoe | Price |
|---|---:|
| Nike Air Force 1 | $ 100 |
| Adidas Superstar | $ 120 |
| Converse Chuck Taylor All Star | $ 80 |
| Vans Old Skool | $ 90 |
| Timberland 6-Inch Premium Boot | $ 150 |
| Dr. Martens 1460 | $ 130 |

Home puts them under a carousel of special offers and a row of categories. Tap a shoe for the detail page with a photo carousel, a plus and a heart.

## Try it on

```sh
flutter pub get
flutter run
```

That gives you the three onboarding pages and the login form. The login isn't connected yet, so to go straight to the store set `initialRoute` in `lib/main.dart` to `HomePage.routeName`, or to `BottomNavigationWidget.routeName` for the version with the bottom bar.

## Not in the box yet

Sizes, filters, cart and checkout, accounts, notifications and payments. The detail page shows one sample shoe for all six, and Search, Cart and Profile in the bottom bar are placeholders.

Shoe names belong to their brands. This is not a real store.
