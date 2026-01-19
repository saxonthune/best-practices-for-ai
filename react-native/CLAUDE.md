# React Native Best Practices

This file provides AI coding assistants with best practices for React Native development.

## Quick Reference

```tsx
import React from 'react';
import {View, Text, StyleSheet} from 'react-native';

const App = () => (
  <View style={styles.container}>
    <Text style={styles.text}>Hello React Native</Text>
  </View>
);

const styles = StyleSheet.create({
  container: {flex: 1, justifyContent: 'center', alignItems: 'center'},
  text: {fontSize: 18},
});

export default App;
```

## Critical Rules

1. **Use Expo for new projects** - `npx create-expo-app@latest`
2. **Flexbox defaults differ from web** - `flexDirection: 'column'`, `flexShrink: 0`
3. **Network images need dimensions** - always specify `width` and `height`
4. **Static images use require()** - `source={require('./image.png')}`
5. **Use StyleSheet.create()** - not inline objects for performance
6. **FlatList for large lists** - not ScrollView, implement `getItemLayout` for fixed heights
7. **Always set `useNativeDriver: true`** - for animations when possible
8. **Remove console.log in production** - use `babel-plugin-transform-remove-console`
9. **Text must be inside `<Text>`** - raw strings cause errors
10. **Test in release builds** - dev mode significantly impacts performance

## Detailed Rules

For comprehensive guidance, reference these files from `.rules/`:

| File | Topic |
|------|-------|
| `.rules/01-setup-and-basics.md` | Project setup, core components, imports |
| `.rules/02-styling-and-layout.md` | StyleSheet, Flexbox, dimensions |
| `.rules/03-lists-and-scrolling.md` | FlatList, SectionList, ScrollView optimization |
| `.rules/04-platform-specific.md` | Platform module, file extensions, version detection |
| `.rules/05-navigation.md` | React Navigation setup and patterns |
| `.rules/06-performance.md` | Optimization, profiling, common bottlenecks |
| `.rules/07-animations.md` | Animated API, LayoutAnimation, native driver |
| `.rules/08-typescript.md` | TypeScript setup, component typing |
| `.rules/09-images-and-assets.md` | Static images, network images, caching |
| `.rules/10-accessibility.md` | Screen reader support, accessibility props |
| `.rules/11-common-errors.md` | Troubleshooting guide |

## Common Patterns

### Controlled TextInput
```tsx
const [text, setText] = useState('');
<TextInput value={text} onChangeText={setText} />
```

### FlatList with keyExtractor
```tsx
<FlatList
  data={items}
  renderItem={({item}) => <Item {...item} />}
  keyExtractor={item => item.id}
  getItemLayout={(data, index) => ({length: 50, offset: 50 * index, index})}
/>
```

### Platform-Specific Code
```tsx
import {Platform, StyleSheet} from 'react-native';

const styles = StyleSheet.create({
  container: {
    paddingTop: Platform.OS === 'ios' ? 20 : 0,
    ...Platform.select({
      ios: {shadowColor: 'black'},
      android: {elevation: 4},
    }),
  },
});
```

### Animated Fade In
```tsx
const fadeAnim = useRef(new Animated.Value(0)).current;

useEffect(() => {
  Animated.timing(fadeAnim, {
    toValue: 1,
    duration: 500,
    useNativeDriver: true,
  }).start();
}, []);

<Animated.View style={{opacity: fadeAnim}}>{children}</Animated.View>
```

### Safe Area Handling
```tsx
import {SafeAreaProvider, SafeAreaView} from 'react-native-safe-area-context';

<SafeAreaProvider>
  <SafeAreaView style={{flex: 1}}>
    {/* content */}
  </SafeAreaView>
</SafeAreaProvider>
```

## Common Errors

| Error | Fix |
|-------|-----|
| "Text strings must be rendered within a `<Text>` component" | Wrap strings in `<Text>` |
| "VirtualizedLists should never be nested" | Use `ListHeaderComponent`/`ListFooterComponent` instead |
| Port 8081 in use | `kill -9 $(lsof -t -i:8081)` or use `--port` flag |
| "Unable to resolve module" | Clear cache: `npx react-native start --reset-cache` |
| Android build fails | `cd android && ./gradlew clean` |
| iOS pod errors | `cd ios && pod install --repo-update` |
| Animation jank | Add `useNativeDriver: true`, avoid animating layout props |
| FlatList not re-rendering | Add `extraData` prop with changing value |
