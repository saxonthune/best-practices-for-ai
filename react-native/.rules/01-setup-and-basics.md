# React Native: Setup and Basics

## Project Creation

### Recommended: Use Expo
```shell
npx create-expo-app@latest
```

Expo provides file-based routing, standard library of native modules, and plugins for native code modifications without managing native files.

### Without a Framework
Only use this approach if you have unusual constraints:
```shell
npx @react-native-community/cli init MyApp
```

## Core Components

React Native uses platform-native components, not web elements:

| React Native | Android | iOS | Web Equivalent |
|--------------|---------|-----|----------------|
| `<View>` | `ViewGroup` | `UIView` | Non-scrolling `<div>` |
| `<Text>` | `TextView` | `UITextView` | `<p>` |
| `<Image>` | `ImageView` | `UIImageView` | `<img>` |
| `<ScrollView>` | `ScrollView` | `UIScrollView` | `<div>` with overflow |
| `<TextInput>` | `EditText` | `UITextField` | `<input type="text">` |

## Critical: Text Rendering

All text must be wrapped in `<Text>` components:

```tsx
// CORRECT
<View>
  <Text>Hello World</Text>
</View>

// WRONG - will crash
<View>
  Hello World
</View>
```

## Minimal Working Example

```tsx
import React from 'react';
import {View, Text, StyleSheet} from 'react-native';

const App = () => {
  return (
    <View style={styles.container}>
      <Text style={styles.text}>Hello React Native</Text>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
  text: {
    fontSize: 24,
  },
});

export default App;
```

## Component Props Pattern

```tsx
type Props = {
  name: string;
  count?: number;
};

function Greeting({name, count = 0}: Props) {
  return (
    <View>
      <Text>Hello {name}!</Text>
      <Text>Count: {count}</Text>
    </View>
  );
}
```

## State Management

```tsx
import {useState} from 'react';
import {View, Text, Button} from 'react-native';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>Count: {count}</Text>
      <Button title="Increment" onPress={() => setCount(count + 1)} />
    </View>
  );
}
```

## Entry Point

Keep `./index.js` as the entry point - do not rename it or the production build may fail:

```tsx
// index.js
import {AppRegistry} from 'react-native';
import App from './App';
import {name as appName} from './app.json';

AppRegistry.registerComponent(appName, () => App);
```

## Safe Area Handling

Always handle safe areas (notches, home indicators):

```tsx
import {SafeAreaProvider, SafeAreaView} from 'react-native-safe-area-context';

export default function App() {
  return (
    <SafeAreaProvider>
      <SafeAreaView style={{flex: 1}}>
        {/* Your app content */}
      </SafeAreaView>
    </SafeAreaProvider>
  );
}
```

Install with:
```shell
npm install react-native-safe-area-context
```
