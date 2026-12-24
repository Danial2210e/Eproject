# Baby Hub – Flutter Shopping App

Baby Hub is an e-commerce app for baby products, built with Flutter and Firebase. Customers can browse products, save favourites and place orders. Admins manage products, categories and orders from the same app.

## Features

### Customer
- Sign up and log in with email and password
- Browse products, categories and special offers
- Search products by name
- Save products to a wishlist
- Add products to a cart and check out
- View orders and their status

### Admin
- Add and view products
- Add and view categories
- Review pending orders and update their status
- View approved, rejected and delivered orders

## Technologies

- **Flutter and Dart** – app and user interface
- **Firebase Authentication** – sign up and login
- **Cloud Firestore** – user profiles and roles
- **Firebase Realtime Database** – products, categories, carts, wishlists and orders
- **image_picker** – choosing product images

## Project Structure

~~~
lib/
├── components/    Reusable widgets
├── controllers/   Product logic
├── model/         Data models
├── screens/       App screens
├── services/      Authentication, cart, order and user services
├── main.dart      App entry point
├── routes.dart    Named routes
└── theme.dart     App theme
~~~

## Getting Started

You need the Flutter SDK (with Dart 3.5.3 or later).

~~~bash
git clone https://github.com/Danial2210e/Eproject.git
cd Eproject
flutter pub get
flutter run
~~~

To use your own Firebase project, replace `android/app/google-services.json` and the web options in `lib/main.dart`.

## Author

**Danial Ahmed** – [GitHub](https://github.com/Danial2210e) | [LinkedIn](https://www.linkedin.com/in/danial-ahmed-a9b1852a9/)
