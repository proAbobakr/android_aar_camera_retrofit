# Camera Retrofit AAR

A modern Android library (AAR) built with MVVM architecture, Jetpack Compose, Material 3, coroutines, Flow, Retrofit, and Hilt dependency injection. This library provides functionality for managing images with backend integration and applying effects.

## Features

- **MVVM Architecture**: Clean separation of concerns with data, domain, and presentation layers
- **Jetpack Compose**: Modern UI toolkit with Material 3 design
- **Coroutines & Flow**: Reactive programming for async operations
- **Retrofit**: HTTP client for backend communication
- **Hilt**: Dependency injection framework
- **Three Main Screens**:
  - Images List: View all images with delete functionality
  - Add Image: Create new images with title and description
  - Image Effects: Apply various effects to images with intensity control

## Integration

### 1. Add Dependencies

In your app's `build.gradle`:

```gradle
dependencies {
    implementation project(':camera_retrofit_aar')
    
    // Required if not already included
    implementation 'com.google.dagger:hilt-android:2.48'
    kapt 'com.google.dagger:hilt-compiler:2.48'
}
```

### 2. Configure Application Class

Ensure your Application class is annotated with `@HiltAndroidApp`:

```kotlin
@HiltAndroidApp
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        // Configure API base URL
        CameraConfig.setBaseUrl("https://your-api-base-url.com/")
    }
}
```

### 3. Use in Your Compose UI

```kotlin
@Composable
fun MyScreen() {
    CameraRetrofitAAR()
}
```

### 4. Custom Navigation (Optional)

If you want to integrate with your existing navigation:

```kotlin
@Composable
fun MyScreen(navController: NavHostController) {
    CameraRetrofitAAR(navController = navController)
}
```

## API Endpoints

The library expects the following REST API endpoints:

### Images
- `GET /images` - Get all images
- `GET /images/{id}` - Get image by ID
- `POST /images` - Create new image
- `PUT /images/{id}` - Update image
- `DELETE /images/{id}` - Delete image

### Effects
- `GET /effects` - Get available effects
- `POST /images/effects` - Apply effect to image

### Request/Response Models

#### Create Image Request
```json
{
  "title": "Image Title",
  "description": "Optional description",
  "image_data": "base64_encoded_image_or_url"
}
```

#### Apply Effect Request
```json
{
  "image_id": "image_id",
  "effect_type": "blur|sepia|vintage|etc",
  "intensity": 1.5
}
```

#### API Response Format
```json
{
  "success": true,
  "data": { /* actual data */ },
  "message": "Success message",
  "error": null
}
```

#### Image Model
```json
{
  "id": "unique_id",
  "url": "https://image-url.com/image.jpg",
  "title": "Image Title",
  "description": "Image description",
  "created_at": "2024-01-01T00:00:00Z",
  "updated_at": "2024-01-01T00:00:00Z",
  "effects": ["blur", "sepia"]
}
```

## Configuration

### Base URL Configuration
```kotlin
CameraConfig.setBaseUrl("https://your-api-base-url.com/")
```

### Theming
The library uses Material 3 theming. You can customize colors by wrapping with your own theme:

```kotlin
@Composable
fun MyThemedCameraAAR() {
    MyAppTheme {
        CameraRetrofitAAR()
    }
}
```

## Architecture

### Data Layer
- **API Service**: Retrofit interface for HTTP calls
- **DTOs**: Data transfer objects for API communication
- **Repository Implementation**: Converts API responses to domain models

### Domain Layer
- **Models**: Business logic models
- **Repository Interface**: Contract for data operations
- **Use Cases**: Single responsibility business logic operations

### Presentation Layer
- **ViewModels**: State management with StateFlow
- **UI Screens**: Composable screens with Material 3
- **Navigation**: Compose Navigation setup

## Requirements

- Android API 24+
- Kotlin 1.8+
- Compose BOM 2024.02.00+
- Hilt 2.48+

## Building the AAR

To build the AAR file:

```bash
./gradlew assembleRelease
```

The AAR file will be generated in `build/outputs/aar/`

## Permissions

The library requires the following permissions (already included in manifest):

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.CAMERA" />
```

## License

This library follows standard Android library practices and can be integrated into any Android application.