You are building a Kotlin Multiplatform library for Bonprix's digital wardrobe app. The library should fetch a list of wardrobe items from a JSON-based API and provide a Kotlin API for a hypothetical Android and iOS application. This API should include the functionality to fetch and filter by color and category.

This challenge is designed to showcase your Kotlin expertise, your understanding of KMP, and your ability to structure code and use the Kotlin ecosystem effectively.

## Requirements
You'll build a Kotlin Multiplatform library that:

- Uses Ktor (Client) to fetch wardrobe items from a remote JSON API
- Allows filtering by category and color
- Shows "compatible items" (e.g., "Oversized Hoodie" goes well with "Jeans")
- Figure out a way to test the library without it being integrated into the applications
    - e.g., printing the output or using a small Compose Multiplatform app