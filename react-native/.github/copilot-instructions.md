# React Native Best Practices for GitHub Copilot

## Critical Rules

1. **All text must be wrapped in `<Text>` components** - Raw strings cause crashes
2. **Flexbox defaults differ from web** - `flexDirection: 'column'`, `flexShrink: 0`
3. **Use `StyleSheet.create()`** - Not inline style objects
4. **Network images require explicit dimensions** - Always specify width and height
5. **Static images use require()** - `source={require('./image.png')}`
6. **Use FlatList for large lists** - Not ScrollView
7. **Always set `useNativeDriver: true`** - For animations when animating transform/opacity
8. **Test in release builds** - Dev mode has significant performance overhead

## Component Patterns

### Basic Component
```tsx
import {View, Text, StyleSheet} from 'react-native';

type Props = {
  title: string;
  subtitle?: string;
};

function Card({title, subtitle}: Props) {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>{title}</Text>
      {subtitle && <Text style={styles.subtitle}>{subtitle}</Text>}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {padding: 16, backgroundColor: '#fff'},
  title: {fontSize: 18, fontWeight: 'bold'},
  subtitle: {fontSize: 14, color: '#666'},
});
```

### Platform-Specific Code
```tsx
import {Platform, StyleSheet} from 'react-native';

const styles = StyleSheet.create({
  shadow: {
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

### Optimized FlatList
```tsx
<FlatList
  data={items}
  renderItem={({item}) => <ListItem item={item} />}
  keyExtractor={item => item.id}
  getItemLayout={(data, index) => ({
    length: ITEM_HEIGHT,
    offset: ITEM_HEIGHT * index,
    index,
  })}
  extraData={selectedId}
/>
```

### Animated Component
```tsx
const fadeAnim = useRef(new Animated.Value(0)).current;

useEffect(() => {
  Animated.timing(fadeAnim, {
    toValue: 1,
    duration: 300,
    useNativeDriver: true,
  }).start();
}, []);

<Animated.View style={{opacity: fadeAnim}}>{children}</Animated.View>
```

### Navigation
```tsx
import {useNavigation} from '@react-navigation/native';

function MyScreen() {
  const navigation = useNavigation();

  return (
    <Button
      title="Go to Details"
      onPress={() => navigation.navigate('Details', {itemId: 42})}
    />
  );
}
```

## Common Mistakes

- Never nest VirtualizedLists (FlatList/SectionList) inside ScrollView
- Never use dynamic paths with require() for images
- Never animate layout properties (width, height, margin) with native driver
- Never forget extraData when FlatList depends on external state
- Always remove console.log statements in production

## Image Patterns

```tsx
// Static image (dimensions auto-detected)
<Image source={require('./icon.png')} />

// Network image (dimensions required)
<Image
  source={{uri: 'https://example.com/image.jpg'}}
  style={{width: 200, height: 200}}
/>
```

## Accessibility

```tsx
<TouchableOpacity
  accessible={true}
  accessibilityLabel="Submit form"
  accessibilityHint="Submits your registration"
  accessibilityRole="button"
  onPress={handleSubmit}
>
  <Text>Submit</Text>
</TouchableOpacity>
```
