# React Native: TypeScript

## Setup

New projects created with React Native CLI or Expo use TypeScript by default.

### Adding to Existing Project

1. Install dependencies:
```shell
npm install -D typescript @react-native/typescript-config @types/jest @types/react @types/react-test-renderer
```

2. Create `tsconfig.json`:
```json
{
  "extends": "@react-native/typescript-config"
}
```

3. Rename `.js` files to `.tsx` (keep `index.js` as-is for bundling).

4. Run type checking:
```shell
npx tsc
```

## How TypeScript Works in React Native

TypeScript is transformed by Babel during bundling. The TypeScript compiler (`tsc`) is only used for type checking, not compilation.

## Component Typing

### Function Components

```tsx
import {View, Text} from 'react-native';

type Props = {
  name: string;
  age?: number;
};

function Greeting({name, age = 0}: Props) {
  return (
    <View>
      <Text>Hello, {name}!</Text>
      {age > 0 && <Text>Age: {age}</Text>}
    </View>
  );
}
```

### With Children

```tsx
import {PropsWithChildren} from 'react';
import {View, ViewStyle} from 'react-native';

type Props = PropsWithChildren<{
  style?: ViewStyle;
}>;

function Container({children, style}: Props) {
  return <View style={style}>{children}</View>;
}
```

### Event Handlers

```tsx
import {TextInput, NativeSyntheticEvent, TextInputChangeEventData} from 'react-native';

function SearchInput() {
  const handleChange = (e: NativeSyntheticEvent<TextInputChangeEventData>) => {
    console.log(e.nativeEvent.text);
  };

  // Or use the simpler onChangeText
  const handleChangeText = (text: string) => {
    console.log(text);
  };

  return <TextInput onChange={handleChange} onChangeText={handleChangeText} />;
}
```

## Style Types

```tsx
import {StyleSheet, ViewStyle, TextStyle, ImageStyle} from 'react-native';

type Styles = {
  container: ViewStyle;
  title: TextStyle;
  image: ImageStyle;
};

const styles = StyleSheet.create<Styles>({
  container: {
    flex: 1,
    padding: 20,
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
  },
  image: {
    width: 100,
    height: 100,
    resizeMode: 'cover',
  },
});
```

## FlatList Typing

```tsx
import {FlatList} from 'react-native';

type Item = {
  id: string;
  title: string;
};

const data: Item[] = [
  {id: '1', title: 'First'},
  {id: '2', title: 'Second'},
];

function ItemList() {
  return (
    <FlatList<Item>
      data={data}
      keyExtractor={item => item.id}
      renderItem={({item}) => <Text>{item.title}</Text>}
    />
  );
}
```

## Navigation Types (React Navigation)

```tsx
import {NativeStackScreenProps} from '@react-navigation/native-stack';

type RootStackParamList = {
  Home: undefined;
  Profile: {userId: string};
  Settings: {section?: string};
};

type ProfileScreenProps = NativeStackScreenProps<RootStackParamList, 'Profile'>;

function ProfileScreen({route, navigation}: ProfileScreenProps) {
  const {userId} = route.params;

  return (
    <Button
      title="Go to Settings"
      onPress={() => navigation.navigate('Settings', {section: 'privacy'})}
    />
  );
}
```

### Typed useNavigation

```tsx
import {useNavigation} from '@react-navigation/native';
import {NativeStackNavigationProp} from '@react-navigation/native-stack';

type NavigationProp = NativeStackNavigationProp<RootStackParamList>;

function MyComponent() {
  const navigation = useNavigation<NavigationProp>();
  navigation.navigate('Profile', {userId: '123'});
}
```

## Refs

```tsx
import {useRef} from 'react';
import {TextInput} from 'react-native';

function Form() {
  const inputRef = useRef<TextInput>(null);

  const focusInput = () => {
    inputRef.current?.focus();
  };

  return <TextInput ref={inputRef} />;
}
```

## Platform-Specific Types

```tsx
import {Platform} from 'react-native';

// Platform.OS type
const isIOS: boolean = Platform.OS === 'ios';

// Platform.select with type safety
const value = Platform.select({
  ios: 'iOS value',
  android: 'Android value',
  default: 'Default value',
});
// value: string

// For components
const Component = Platform.select({
  ios: () => require('./Component.ios').default,
  android: () => require('./Component.android').default,
})!();
```

## Custom Path Aliases

1. Update `tsconfig.json`:
```json
{
  "extends": "@react-native/typescript-config",
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@components/*": ["src/components/*"],
      "@utils/*": ["src/utils/*"]
    }
  }
}
```

2. Install and configure babel-plugin-module-resolver:
```shell
npm install --save-dev babel-plugin-module-resolver
```

```js
// babel.config.js
module.exports = {
  presets: ['module:metro-react-native-babel-preset'],
  plugins: [
    [
      'module-resolver',
      {
        root: ['./src'],
        extensions: ['.ios.js', '.android.js', '.js', '.ts', '.tsx', '.json'],
        alias: {
          '@components': './src/components',
          '@utils': './src/utils',
        },
      },
    ],
  ],
};
```

## Common Type Imports

```tsx
import {
  // Style types
  ViewStyle,
  TextStyle,
  ImageStyle,
  StyleProp,

  // Event types
  GestureResponderEvent,
  NativeSyntheticEvent,
  TextInputChangeEventData,
  TextInputSubmitEditingEventData,
  NativeScrollEvent,
  LayoutChangeEvent,

  // Component props (for extension)
  ViewProps,
  TextProps,
  ImageProps,
  TextInputProps,
  TouchableOpacityProps,
  FlatListProps,
  ScrollViewProps,

  // Layout
  LayoutRectangle,
  FlexAlignType,
} from 'react-native';
```

## Strict Mode

For new projects, enable strict TypeScript:

```json
{
  "extends": "@react-native/typescript-config",
  "compilerOptions": {
    "strict": true
  }
}
```
