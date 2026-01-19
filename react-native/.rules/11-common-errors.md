# React Native: Common Errors and Troubleshooting

## Text Rendering Error

**Error:** `Text strings must be rendered within a <Text> component`

```tsx
// BAD
<View>
  Hello World
</View>

// GOOD
<View>
  <Text>Hello World</Text>
</View>

// Also bad - conditional rendering with string
<View>
  {isVisible && 'Show this'}
</View>

// GOOD
<View>
  {isVisible && <Text>Show this</Text>}
</View>
```

## Port Already in Use

**Error:** `Metro bundler can't start - port 8081 in use`

```shell
# Find and kill process on port 8081
lsof -i :8081
kill -9 <PID>

# Or use different port
npm start -- --port=8088
yarn start --port 8088
```

## Unable to Resolve Module

**Error:** `Unable to resolve module X from path/to/file`

```shell
# Clear Metro cache
npx react-native start --reset-cache

# Or with Expo
npx expo start --clear

# Clean and reinstall
rm -rf node_modules
npm install

# iOS pods
cd ios && pod install --repo-update
```

## VirtualizedLists Should Never Be Nested

**Error:** `VirtualizedLists should never be nested inside plain ScrollViews`

```tsx
// BAD
<ScrollView>
  <FlatList data={data} />
</ScrollView>

// GOOD - Use FlatList features
<FlatList
  ListHeaderComponent={<Header />}
  ListFooterComponent={<Footer />}
  data={data}
  renderItem={renderItem}
/>

// Or use nestedScrollEnabled (not recommended)
<ScrollView nestedScrollEnabled>
  <FlatList data={data} scrollEnabled={false} />
</ScrollView>
```

## Android Build Failures

**Error:** `Execution failed for task ':app:...'`

```shell
# Clean Gradle
cd android && ./gradlew clean

# Clear Gradle cache
cd android && ./gradlew cleanBuildCache

# If gradlew not executable
chmod +x android/gradlew
```

## iOS Pod Errors

**Error:** `CocoaPods could not find compatible versions`

```shell
cd ios

# Update repo and install
pod install --repo-update

# Or clean install
rm -rf Pods Podfile.lock
pod install

# Clear derived data
rm -rf ~/Library/Developer/Xcode/DerivedData
```

## FlatList Not Re-rendering

**Issue:** FlatList doesn't update when data changes

```tsx
// FlatList is a PureComponent - add extraData
const [selectedId, setSelectedId] = useState(null);

<FlatList
  data={data}
  extraData={selectedId}  // Forces re-render when this changes
  renderItem={renderItem}
/>
```

## Animation Jank

**Issue:** Animations are choppy

```tsx
// Always use native driver for transform/opacity
Animated.timing(value, {
  toValue: 1,
  duration: 300,
  useNativeDriver: true,  // Add this
}).start();

// For layout animations, use LayoutAnimation or accept JS thread
// Native driver doesn't support: width, height, margin, padding
```

## Images Not Displaying

**Issue:** Network images don't show

```tsx
// Network images require dimensions
<Image
  source={{uri: 'https://example.com/image.jpg'}}
  style={{width: 200, height: 200}}  // Required!
/>
```

**Issue:** Local images don't show

```tsx
// Ensure static path
<Image source={require('./image.png')} />  // GOOD
<Image source={require('./' + name + '.png')} />  // BAD - dynamic path
```

## Touchable Not Responding

**Issue:** Button presses don't register

```tsx
// Check for overlapping views with pointer events
<View pointerEvents="none">  // This blocks touches to children
  <TouchableOpacity />
</View>

// Fix z-index issues
<View style={{zIndex: 1}}>
  <TouchableOpacity />
</View>

// Ensure hitSlop for small targets
<TouchableOpacity hitSlop={{top: 10, bottom: 10, left: 10, right: 10}}>
  <SmallIcon />
</TouchableOpacity>
```

## Keyboard Issues

**Issue:** Keyboard covers input

```tsx
import {KeyboardAvoidingView, Platform} from 'react-native';

<KeyboardAvoidingView
  behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
  style={{flex: 1}}
>
  <TextInput />
</KeyboardAvoidingView>
```

**Issue:** Keyboard doesn't dismiss

```tsx
import {Keyboard, TouchableWithoutFeedback} from 'react-native';

<TouchableWithoutFeedback onPress={Keyboard.dismiss}>
  <View style={{flex: 1}}>
    {/* Content */}
  </View>
</TouchableWithoutFeedback>
```

## inotify Watchers (Linux)

**Error:** `ENOSPC: System limit for number of file watchers reached`

```shell
echo fs.inotify.max_user_watches=582222 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p
```

## WebSocket/Firebase Import Order

**Error:** `No transports available`

```tsx
// Import React Native BEFORE libraries that use WebSockets
import React from 'react';
import {View} from 'react-native';
import Firebase from 'firebase';  // After react-native
```

## Android Release Build Crashes

**Issue:** App works in debug but crashes in release

1. Enable Hermes (usually default):
```groovy
// android/app/build.gradle
def enableHermes = true
```

2. Check ProGuard rules if using native modules

3. Check for __DEV__ only code:
```tsx
if (__DEV__) {
  // This code won't exist in release
}
```

## General Debugging Steps

1. **Clear all caches:**
```shell
# Watchman
watchman watch-del-all

# Metro
npx react-native start --reset-cache

# npm
npm cache clean --force
rm -rf node_modules && npm install

# iOS
cd ios && rm -rf Pods Podfile.lock && pod install

# Android
cd android && ./gradlew clean
```

2. **Check React Native version compatibility:**
```shell
npx react-native info
```

3. **Upgrade helper:**
https://react-native-community.github.io/upgrade-helper/

4. **Search GitHub issues:**
https://github.com/facebook/react-native/issues
