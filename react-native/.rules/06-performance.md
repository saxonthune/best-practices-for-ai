# React Native: Performance

## Understanding Frame Rates

React Native targets 60fps. Two threads matter:

1. **JS Thread** - runs React, business logic, API calls
2. **UI Thread** - handles native rendering, gestures

## Development vs Production

**Always test performance in release builds.** Dev mode adds significant overhead:

```shell
# iOS
npx react-native run-ios --mode Release

# Android
npx react-native run-android --mode release
```

## Common Performance Problems

### 1. Console.log Statements

Remove in production using babel plugin:

```shell
npm install --save-dev babel-plugin-transform-remove-console
```

```js
// babel.config.js
module.exports = {
  presets: ['module:metro-react-native-babel-preset'],
  env: {
    production: {
      plugins: ['transform-remove-console'],
    },
  },
};
```

### 2. Slow FlatList Rendering

```tsx
// Implement getItemLayout for fixed heights
<FlatList
  data={data}
  renderItem={renderItem}
  getItemLayout={(data, index) => ({
    length: ITEM_HEIGHT,
    offset: ITEM_HEIGHT * index,
    index,
  })}
/>

// Consider FlashList for better performance
import {FlashList} from '@shopify/flash-list';

<FlashList
  data={data}
  renderItem={renderItem}
  estimatedItemSize={50}
/>
```

### 3. Animation Jank

Use native driver when possible:

```tsx
Animated.timing(fadeAnim, {
  toValue: 1,
  duration: 300,
  useNativeDriver: true,  // Required for smooth animations
}).start();
```

**Native driver limitations:**
- Only works with non-layout properties: `opacity`, `transform`
- Does not work with: `width`, `height`, `padding`, `margin`, flexbox props

### 4. Expensive Re-renders

```tsx
// Use React.memo for functional components
const Item = memo(({title, onPress}: ItemProps) => (
  <TouchableOpacity onPress={onPress}>
    <Text>{title}</Text>
  </TouchableOpacity>
));

// Use useCallback for event handlers
const handlePress = useCallback(() => {
  doSomething(id);
}, [id]);

// Use useMemo for expensive computations
const sortedData = useMemo(() => {
  return data.sort((a, b) => a.name.localeCompare(b.name));
}, [data]);
```

### 5. Heavy JS During Animations

Use InteractionManager to defer work:

```tsx
import {InteractionManager} from 'react-native';

InteractionManager.runAfterInteractions(() => {
  // Expensive operation runs after animations complete
  loadData();
});
```

### 6. Image Performance on Android

Use hardware texture for moving views:

```tsx
<Animated.View
  style={{
    transform: [{translateX: pan.x}],
  }}
  renderToHardwareTextureAndroid={true}  // Android only
/>
```

### 7. Large Images

- Resize images on server to display size
- Use appropriate `resizeMode`
- Consider `react-native-fast-image` for caching

```tsx
<Image
  source={{uri: imageUrl}}
  style={{width: 100, height: 100}}
  resizeMode="cover"
/>
```

## TouchableOpacity Lag

Wrap expensive onPress handlers:

```tsx
function handleOnPress() {
  requestAnimationFrame(() => {
    expensiveOperation();
  });
}
```

## Profiling

### Enable Performance Monitor
```tsx
// In Dev Menu
// Toggle "Show Perf Monitor"
```

### Use React DevTools Profiler
```shell
npx react-devtools
```

### Systrace (Android)
```tsx
import {Systrace} from 'react-native';

Systrace.beginEvent('MyEvent');
// ... code to measure
Systrace.endEvent();
```

## Bundle Size

### Enable Hermes (Default in New Projects)
Hermes improves startup time and reduces memory usage.

```js
// android/gradle.properties
hermesEnabled=true

// ios/Podfile
:hermes_enabled => true
```

### Analyze Bundle
```shell
npx react-native-bundle-visualizer
```

## Memory Optimization

### Remove Listeners
```tsx
useEffect(() => {
  const subscription = someEmitter.addListener('event', handler);
  return () => subscription.remove();
}, []);
```

### Avoid Memory Leaks
```tsx
useEffect(() => {
  let mounted = true;

  fetchData().then(data => {
    if (mounted) {
      setData(data);
    }
  });

  return () => {
    mounted = false;
  };
}, []);
```

## Quick Wins Checklist

1. [ ] Test in release mode, not dev
2. [ ] Remove console.log statements
3. [ ] Use `useNativeDriver: true` for animations
4. [ ] Implement `getItemLayout` for FlatList
5. [ ] Memoize expensive computations with `useMemo`
6. [ ] Wrap components with `memo()` where appropriate
7. [ ] Use `useCallback` for event handlers passed to children
8. [ ] Defer heavy work with `InteractionManager`
9. [ ] Keep images at display size
10. [ ] Enable Hermes engine
