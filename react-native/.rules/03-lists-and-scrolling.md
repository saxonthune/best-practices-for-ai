# React Native: Lists and Scrolling

## Choosing the Right Component

| Component | Use Case |
|-----------|----------|
| `FlatList` | Large lists of similar items |
| `SectionList` | Grouped lists with headers |
| `ScrollView` | Small amount of content, mixed content types |
| `VirtualizedList` | Custom data structures |

## FlatList Basics

```tsx
import {FlatList, View, Text} from 'react-native';

type Item = {id: string; title: string};

const DATA: Item[] = [
  {id: '1', title: 'First Item'},
  {id: '2', title: 'Second Item'},
  {id: '3', title: 'Third Item'},
];

function MyList() {
  return (
    <FlatList
      data={DATA}
      renderItem={({item}) => <Text>{item.title}</Text>}
      keyExtractor={item => item.id}
    />
  );
}
```

## FlatList Optimization

### Always Implement getItemLayout for Fixed Heights
```tsx
<FlatList
  data={data}
  renderItem={renderItem}
  keyExtractor={item => item.id}
  getItemLayout={(data, index) => ({
    length: ITEM_HEIGHT,
    offset: ITEM_HEIGHT * index,
    index,
  })}
/>
```

### Use extraData for Re-renders
FlatList is a PureComponent - it won't re-render unless props change:

```tsx
const [selectedId, setSelectedId] = useState<string>();

<FlatList
  data={data}
  extraData={selectedId}  // Forces re-render when selection changes
  renderItem={({item}) => (
    <Item
      selected={item.id === selectedId}
      onPress={() => setSelectedId(item.id)}
    />
  )}
/>
```

### Optimize renderItem
```tsx
// Extract to component and memoize
const Item = memo(({title, onPress}: ItemProps) => (
  <TouchableOpacity onPress={onPress}>
    <Text>{title}</Text>
  </TouchableOpacity>
));

// Use useCallback for stable references
const renderItem = useCallback(
  ({item}: {item: ItemType}) => <Item title={item.title} onPress={() => handlePress(item.id)} />,
  [handlePress]
);
```

## FlatList Features

### Pull to Refresh
```tsx
const [refreshing, setRefreshing] = useState(false);

const onRefresh = useCallback(() => {
  setRefreshing(true);
  fetchData().then(() => setRefreshing(false));
}, []);

<FlatList
  data={data}
  renderItem={renderItem}
  refreshing={refreshing}
  onRefresh={onRefresh}
/>
```

### Infinite Scroll
```tsx
<FlatList
  data={data}
  renderItem={renderItem}
  onEndReached={loadMore}
  onEndReachedThreshold={0.5}  // Load when 50% from end
  ListFooterComponent={loading ? <ActivityIndicator /> : null}
/>
```

### Headers and Footers
```tsx
<FlatList
  data={data}
  renderItem={renderItem}
  ListHeaderComponent={<Header />}
  ListFooterComponent={<Footer />}
  ListEmptyComponent={<EmptyState />}
  ItemSeparatorComponent={() => <View style={styles.separator} />}
/>
```

### Horizontal Lists
```tsx
<FlatList
  horizontal
  data={data}
  renderItem={renderItem}
  showsHorizontalScrollIndicator={false}
/>
```

### Multi-Column Grid
```tsx
<FlatList
  data={data}
  renderItem={renderItem}
  numColumns={2}
  columnWrapperStyle={styles.row}
/>
```

## SectionList

```tsx
import {SectionList, Text, View} from 'react-native';

const DATA = [
  {
    title: 'Main dishes',
    data: ['Pizza', 'Burger', 'Risotto'],
  },
  {
    title: 'Desserts',
    data: ['Cheesecake', 'Ice cream'],
  },
];

<SectionList
  sections={DATA}
  keyExtractor={(item, index) => item + index}
  renderItem={({item}) => <Text>{item}</Text>}
  renderSectionHeader={({section: {title}}) => (
    <Text style={styles.header}>{title}</Text>
  )}
/>
```

## ScrollView Best Practices

Use ScrollView only for small, bounded content:

```tsx
<ScrollView
  contentContainerStyle={styles.scrollContent}
  showsVerticalScrollIndicator={false}
  keyboardShouldPersistTaps="handled"
>
  {/* Limited content */}
</ScrollView>
```

## Common Anti-Patterns

### Never Nest VirtualizedLists
```tsx
// BAD - causes warning and performance issues
<ScrollView>
  <FlatList data={data} />
</ScrollView>

// GOOD - use FlatList features
<FlatList
  ListHeaderComponent={<Header />}
  data={data}
  renderItem={renderItem}
/>
```

### Avoid Heavy renderItem
```tsx
// BAD - expensive computation in renderItem
renderItem={({item}) => {
  const computed = expensiveCalculation(item);
  return <Item data={computed} />;
}}

// GOOD - compute before or memoize
const processedData = useMemo(() => data.map(expensiveCalculation), [data]);
```

## Performance Tips

1. **Use windowSize** to reduce memory: `windowSize={5}`
2. **Increase initialNumToRender** for above-fold content
3. **Use removeClippedSubviews** on Android (default true)
4. **Consider FlashList** from Shopify for better performance:
   ```shell
   npm install @shopify/flash-list
   ```
