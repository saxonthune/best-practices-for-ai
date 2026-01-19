# React Native: Navigation

## React Navigation

The recommended navigation library for React Native.

### Installation

```shell
npm install @react-navigation/native @react-navigation/native-stack
```

For Expo:
```shell
npx expo install react-native-screens react-native-safe-area-context
```

For bare React Native:
```shell
npm install react-native-screens react-native-safe-area-context
cd ios && pod install
```

### Basic Stack Navigator

```tsx
import {createStaticNavigation} from '@react-navigation/native';
import {createNativeStackNavigator} from '@react-navigation/native-stack';

function HomeScreen() {
  const navigation = useNavigation();
  return (
    <View>
      <Text>Home Screen</Text>
      <Button
        title="Go to Details"
        onPress={() => navigation.navigate('Details', {itemId: 42})}
      />
    </View>
  );
}

function DetailsScreen({route}) {
  const {itemId} = route.params;
  return <Text>Details for item {itemId}</Text>;
}

const RootStack = createNativeStackNavigator({
  screens: {
    Home: {
      screen: HomeScreen,
      options: {title: 'Welcome'},
    },
    Details: {
      screen: DetailsScreen,
    },
  },
});

const Navigation = createStaticNavigation(RootStack);

export default function App() {
  return <Navigation />;
}
```

### useNavigation Hook

```tsx
import {useNavigation} from '@react-navigation/native';

function MyComponent() {
  const navigation = useNavigation();

  return (
    <Button
      title="Navigate"
      onPress={() => navigation.navigate('ScreenName', {param: 'value'})}
    />
  );
}
```

### Common Navigation Actions

```tsx
// Navigate to a screen
navigation.navigate('ScreenName');

// Navigate with params
navigation.navigate('ScreenName', {userId: 123});

// Go back
navigation.goBack();

// Go to first screen in stack
navigation.popToTop();

// Replace current screen
navigation.replace('ScreenName');

// Push new instance (even if already in stack)
navigation.push('ScreenName');
```

### Reading Route Params

```tsx
function ProfileScreen({route}) {
  const {userId, name} = route.params;
  return <Text>Profile: {name}</Text>;
}

// With TypeScript
type ProfileParams = {
  userId: string;
  name: string;
};

function ProfileScreen({route}: {route: {params: ProfileParams}}) {
  const {userId, name} = route.params;
  return <Text>Profile: {name}</Text>;
}
```

### Tab Navigation

```shell
npm install @react-navigation/bottom-tabs
```

```tsx
import {createBottomTabNavigator} from '@react-navigation/bottom-tabs';

const Tab = createBottomTabNavigator({
  screens: {
    Home: HomeScreen,
    Settings: SettingsScreen,
  },
});
```

### Drawer Navigation

```shell
npm install @react-navigation/drawer react-native-gesture-handler react-native-reanimated
```

```tsx
import {createDrawerNavigator} from '@react-navigation/drawer';

const Drawer = createDrawerNavigator({
  screens: {
    Home: HomeScreen,
    Profile: ProfileScreen,
  },
});
```

### Screen Options

```tsx
const Stack = createNativeStackNavigator({
  screens: {
    Home: {
      screen: HomeScreen,
      options: {
        title: 'Home',
        headerStyle: {backgroundColor: '#f4511e'},
        headerTintColor: '#fff',
        headerTitleStyle: {fontWeight: 'bold'},
      },
    },
  },
});
```

### Dynamic Options

```tsx
function ProfileScreen({navigation, route}) {
  useLayoutEffect(() => {
    navigation.setOptions({
      title: route.params.name,
    });
  }, [navigation, route.params.name]);

  return <View />;
}
```

### Deep Linking

```tsx
const linking = {
  prefixes: ['myapp://', 'https://myapp.com'],
  config: {
    screens: {
      Home: 'home',
      Profile: 'user/:id',
      Settings: 'settings',
    },
  },
};

<NavigationContainer linking={linking}>
  {/* ... */}
</NavigationContainer>
```

### Authentication Flow Pattern

```tsx
function App() {
  const [isSignedIn, setIsSignedIn] = useState(false);

  return (
    <NavigationContainer>
      {isSignedIn ? (
        <Stack.Navigator>
          <Stack.Screen name="Home" component={HomeScreen} />
        </Stack.Navigator>
      ) : (
        <Stack.Navigator>
          <Stack.Screen name="SignIn" component={SignInScreen} />
        </Stack.Navigator>
      )}
    </NavigationContainer>
  );
}
```

## Alternative: Expo Router

If using Expo, consider Expo Router for file-based routing:

```shell
npx create-expo-app --template tabs
```

File structure defines routes:
```
app/
  (tabs)/
    index.tsx      # /
    settings.tsx   # /settings
  user/
    [id].tsx       # /user/123
```
