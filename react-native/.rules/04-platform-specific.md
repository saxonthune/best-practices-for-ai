# React Native: Platform-Specific Code

## Platform Module

Use `Platform.OS` for simple conditional logic:

```tsx
import {Platform, StyleSheet} from 'react-native';

const styles = StyleSheet.create({
  container: {
    height: Platform.OS === 'ios' ? 200 : 100,
  },
});
```

## Platform.select

For more complex platform-specific values:

```tsx
import {Platform, StyleSheet} from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    ...Platform.select({
      ios: {
        backgroundColor: 'red',
      },
      android: {
        backgroundColor: 'green',
      },
      default: {
        // Web or other platforms
        backgroundColor: 'blue',
      },
    }),
  },
});
```

## Platform-Specific Components

```tsx
const Component = Platform.select({
  ios: () => require('./Component.ios'),
  android: () => require('./Component.android'),
})();

// Or for native vs web
const Component = Platform.select({
  native: () => require('./Component.native'),
  default: () => require('./Component.web'),
})();
```

## Version Detection

### Android API Version
```tsx
import {Platform} from 'react-native';

if (Platform.OS === 'android' && Platform.Version >= 21) {
  // Android 5.0 (Lollipop) or higher
}
```

Note: `Platform.Version` is the Android API level (e.g., 25 for Android 7.1), not the OS version.

### iOS Version
```tsx
import {Platform} from 'react-native';

if (Platform.OS === 'ios') {
  const majorVersion = parseInt(Platform.Version, 10);
  if (majorVersion >= 14) {
    // iOS 14 or higher
  }
}
```

## Platform-Specific File Extensions

For complex platform differences, use separate files:

```
BigButton.ios.tsx
BigButton.android.tsx
```

Import without the extension:
```tsx
import BigButton from './BigButton';
// React Native automatically picks the right file
```

## Native-Specific Extensions

Share code between React Native platforms while having web-specific code:

```
Container.js          # Web (webpack, Rollup)
Container.native.js   # React Native (iOS + Android)
```

```tsx
import Container from './Container';
// Metro picks .native.js for React Native
// Web bundlers pick .js
```

## Common Platform Differences

### Shadows
```tsx
const styles = StyleSheet.create({
  card: {
    ...Platform.select({
      ios: {
        shadowColor: '#000',
        shadowOffset: {width: 0, height: 2},
        shadowOpacity: 0.25,
        shadowRadius: 4,
      },
      android: {
        elevation: 4,
      },
    }),
  },
});
```

### Status Bar Height
```tsx
import {Platform, StatusBar} from 'react-native';

const statusBarHeight = Platform.select({
  ios: 20,
  android: StatusBar.currentHeight,
  default: 0,
});
```

### Font Family
```tsx
const styles = StyleSheet.create({
  text: {
    fontFamily: Platform.select({
      ios: 'Helvetica Neue',
      android: 'Roboto',
      default: 'System',
    }),
  },
});
```

### Touch Feedback
```tsx
import {Platform, TouchableNativeFeedback, TouchableOpacity} from 'react-native';

const Touchable = Platform.OS === 'android'
  ? TouchableNativeFeedback
  : TouchableOpacity;
```

Or use `Pressable` for cross-platform:
```tsx
import {Pressable} from 'react-native';

<Pressable
  style={({pressed}) => [
    styles.button,
    pressed && styles.pressed,
  ]}
  android_ripple={{color: 'rgba(0,0,0,0.1)'}}
>
  <Text>Press Me</Text>
</Pressable>
```

## Platform-Specific Props

Some props only work on specific platforms. They are annotated with `@platform` in the documentation:

```tsx
<TextInput
  // iOS only
  keyboardAppearance="dark"
  clearButtonMode="while-editing"

  // Android only
  numberOfLines={4}
  underlineColorAndroid="transparent"
/>
```

## Build Configuration

Configure different behavior for debug vs release:

```tsx
if (__DEV__) {
  console.log('Running in development mode');
}
```

This is automatically set based on the build configuration.
