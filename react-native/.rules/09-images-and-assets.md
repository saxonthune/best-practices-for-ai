# React Native: Images and Assets

## Static Images

Place images in your source tree and use `require()`:

```tsx
<Image source={require('./assets/icon.png')} />
```

### Multi-Resolution Support

Provide images for different screen densities:

```
assets/
  icon.png        # @1x (baseline)
  icon@2x.png     # @2x (iPhone 7)
  icon@3x.png     # @3x (iPhone 7 Plus)
```

The bundler automatically selects the appropriate image based on device density.

### Benefits of Static Images

- Same system on Android and iOS
- Images live alongside code
- No global namespace conflicts
- Only used images are bundled
- Dimensions are known at build time

## Important: Static Paths

Image paths must be known statically:

```tsx
// GOOD - static path
<Image source={require('./icon.png')} />

// BAD - dynamic path won't work
const icon = isActive ? 'icon-active' : 'icon-inactive';
<Image source={require('./' + icon + '.png')} />

// GOOD - conditional requires
const icon = isActive
  ? require('./icon-active.png')
  : require('./icon-inactive.png');
<Image source={icon} />
```

## Network Images

Network images **require explicit dimensions**:

```tsx
// GOOD
<Image
  source={{uri: 'https://example.com/image.jpg'}}
  style={{width: 200, height: 200}}
/>

// BAD - will not display
<Image source={{uri: 'https://example.com/image.jpg'}} />
```

### Request Options

```tsx
<Image
  source={{
    uri: 'https://example.com/image.jpg',
    method: 'POST',
    headers: {
      Authorization: 'Bearer token',
    },
    body: 'request body',
  }}
  style={{width: 200, height: 200}}
/>
```

### Cache Control (iOS)

```tsx
<Image
  source={{
    uri: 'https://example.com/image.jpg',
    cache: 'force-cache',  // 'default', 'reload', 'force-cache', 'only-if-cached'
  }}
  style={{width: 200, height: 200}}
/>
```

## Base64 Images

For small, dynamic images:

```tsx
<Image
  source={{
    uri: 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUg...',
  }}
  style={{width: 50, height: 50}}
/>
```

Only use for very small images (icons from database, etc.).

## Hybrid App Resources

For images bundled in native apps:

### iOS (Asset Catalogs) / Android (Drawable)

```tsx
<Image
  source={{uri: 'app_icon'}}  // No extension
  style={{width: 40, height: 40}}
/>
```

### Android Assets Folder

```tsx
<Image
  source={{uri: 'asset:/app_icon.png'}}
  style={{width: 40, height: 40}}
/>
```

## Background Images

Use `ImageBackground` for container images:

```tsx
import {ImageBackground, Text} from 'react-native';

<ImageBackground
  source={require('./background.png')}
  style={{width: '100%', height: 200}}
>
  <Text>Content on top</Text>
</ImageBackground>
```

**Note:** `ImageBackground` has basic implementation. For complex use cases, create a custom component.

## Image Resize Modes

```tsx
<Image
  source={require('./image.png')}
  style={{width: 200, height: 200}}
  resizeMode="cover"  // 'cover', 'contain', 'stretch', 'repeat', 'center'
/>
```

| Mode | Description |
|------|-------------|
| `cover` | Scale to fill, crop excess (default) |
| `contain` | Scale to fit, may show background |
| `stretch` | Stretch to fill dimensions |
| `repeat` | Tile image (iOS only) |
| `center` | Center without scaling |

## Performance Tips

### 1. Use Appropriate Sizes

Don't load full-resolution images for thumbnails:

```tsx
// Resize on server or use CDN transforms
<Image
  source={{uri: `${baseUrl}?width=200`}}
  style={{width: 100, height: 100}}
/>
```

### 2. For Large Lists, Use FastImage

```shell
npm install react-native-fast-image
```

```tsx
import FastImage from 'react-native-fast-image';

<FastImage
  source={{
    uri: 'https://example.com/image.jpg',
    priority: FastImage.priority.normal,
  }}
  style={{width: 200, height: 200}}
  resizeMode={FastImage.resizeMode.cover}
/>
```

### 3. Prefetch Images

```tsx
Image.prefetch('https://example.com/image.jpg');
```

## Static Non-Image Assets

The `require()` syntax works for other file types:

```tsx
const video = require('./video.mp4');
const sound = require('./sound.mp3');
const document = require('./document.pdf');
```

Supported types include `.mp3`, `.wav`, `.mp4`, `.mov`, `.html`, `.pdf`, and more.

## iOS Border Radius Warning

These corner-specific props may be ignored on iOS Image:

- `borderTopLeftRadius`
- `borderTopRightRadius`
- `borderBottomLeftRadius`
- `borderBottomRightRadius`

Wrap in a View with overflow: hidden if needed:

```tsx
<View style={{borderRadius: 10, overflow: 'hidden'}}>
  <Image source={...} style={{width: 100, height: 100}} />
</View>
```

## Android Drawable Resources

Load XML vector drawables:

```tsx
// From assets alongside JS
<Image
  source={require('./icon.xml')}
  style={{width: 40, height: 40}}
/>

// From Android drawable folder
<Image
  source={{uri: 'ic_launcher'}}
  style={{width: 40, height: 40}}
/>
```
