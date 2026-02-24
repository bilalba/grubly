# Grubly

Food delivery demo iOS app built with SwiftUI.

## Build

```bash
xcodebuild build \
  -project Grubly.xcodeproj \
  -scheme Grubly \
  -sdk iphonesimulator \
  -configuration Debug \
  -derivedDataPath build \
  CODE_SIGNING_ALLOWED=NO
```

## Project Structure

- `Grubly/` - App source code (SwiftUI, iOS 16.6+, no external dependencies)
  - `Models.swift` - Data models: Product, CartItem, Order, DeliveryAddress, etc.
  - `DataManager.swift` - Loads product data from `products.json`
  - `CartManager.swift` - Cart state management
  - `HomeView.swift` - Main browsing view with cuisine categories and featured dishes
  - `SearchView.swift` - Search with price range filters and sort options
  - `CartView.swift` - Shopping cart
  - `CheckoutView.swift` - Multi-step checkout flow
  - `ProductDetailView.swift` - Item details, nutrition, reviews
  - `ProfileView.swift` - User profile, order history
  - `ImageHelper.swift` - Image loading utilities
  - `products.json` - Product catalog data
- `GrublyTests/` - Unit tests
- `GrublyUITests/` - UI tests
- `.github/workflows/build-and-upload.yml` - CI: builds simulator .app and uploads to AutoDevice

## Architecture

- Categories: Pizza, Sushi, Mexican, Burgers, Healthy (see `ProductCategory` enum)
- Product images are referenced by URL string in `products.json`, loaded via `ImageHelper`
- Cart state is managed by `CartManager` (ObservableObject)
- No networking layer — all data is local from `products.json`
