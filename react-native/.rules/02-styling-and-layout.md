# React Native: Styling and Layout

## StyleSheet

Always use `StyleSheet.create()` for performance optimization:

```tsx
import {StyleSheet, View, Text} from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
  },
  text: {
    fontSize: 18,
    color: '#333',
  },
});

// Usage
<View style={styles.container}>
  <Text style={styles.text}>Hello</Text>
</View>
```

## Combining Styles

```tsx
// Array syntax
<View style={[styles.base, styles.highlighted]} />

// Conditional styling
<View style={[styles.base, isActive && styles.active]} />

// Inline override (use sparingly)
<View style={[styles.container, {marginTop: 20}]} />
```

## Flexbox Differences from Web

React Native's Flexbox has different defaults:

| Property | React Native Default | Web Default |
|----------|---------------------|-------------|
| `flexDirection` | `column` | `row` |
| `alignContent` | `flex-start` | `stretch` |
| `flexShrink` | `0` | `1` |
| `flex` | Only supports single number | Supports shorthand |

## Common Layout Patterns

### Centering Content
```tsx
const styles = StyleSheet.create({
  center: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});
```

### Row Layout
```tsx
const styles = StyleSheet.create({
  row: {
    flexDirection: 'row',
    alignItems: 'center',
  },
});
```

### Space Between Items
```tsx
const styles = StyleSheet.create({
  spaceBetween: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
});
```

### Absolute Positioning
```tsx
const styles = StyleSheet.create({
  overlay: {
    position: 'absolute',
    top: 0,
    left: 0,
    right: 0,
    bottom: 0,
  },
});
```

## Gap Property

Use `gap`, `rowGap`, and `columnGap` for spacing:

```tsx
const styles = StyleSheet.create({
  container: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 10,          // Both row and column
    rowGap: 8,        // Between rows
    columnGap: 12,    // Between columns
  },
});
```

## Dimensions

### Fixed Dimensions
```tsx
<View style={{width: 100, height: 100}} />
```

### Percentage Dimensions
```tsx
<View style={{width: '50%', height: '100%'}} />
```

### Flex Fill
```tsx
<View style={{flex: 1}} /> {/* Takes remaining space */}
```

### Screen Dimensions
```tsx
import {useWindowDimensions} from 'react-native';

function MyComponent() {
  const {width, height} = useWindowDimensions();
  return <View style={{width: width * 0.8}} />;
}
```

## Platform-Specific Styles

```tsx
import {Platform, StyleSheet} from 'react-native';

const styles = StyleSheet.create({
  container: {
    ...Platform.select({
      ios: {
        shadowColor: 'black',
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

## Text Styling

Text styles only work on `<Text>` components:

```tsx
const styles = StyleSheet.create({
  text: {
    fontSize: 16,
    fontWeight: 'bold',      // 'normal', 'bold', '100'-'900'
    fontStyle: 'italic',
    color: '#333',
    textAlign: 'center',     // 'left', 'right', 'center', 'justify'
    textDecorationLine: 'underline',
    lineHeight: 24,
    letterSpacing: 1,
  },
});
```

## Border Radius

```tsx
const styles = StyleSheet.create({
  rounded: {
    borderRadius: 8,
  },
  circle: {
    width: 50,
    height: 50,
    borderRadius: 25, // Half of width/height
  },
  customCorners: {
    borderTopLeftRadius: 10,
    borderTopRightRadius: 10,
    borderBottomLeftRadius: 0,
    borderBottomRightRadius: 0,
  },
});
```

## Avoid These Patterns

```tsx
// BAD: Inline objects cause re-renders
<View style={{flex: 1, padding: 20}} />

// GOOD: Use StyleSheet
<View style={styles.container} />

// BAD: Percentage on transform
transform: [{translateX: '50%'}]

// GOOD: Use Dimensions or layout callbacks
transform: [{translateX: width * 0.5}]
```
