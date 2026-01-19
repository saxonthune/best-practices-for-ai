# React Native: Animations

## Animated API

The primary animation system for granular control.

### Basic Fade In

```tsx
import {useRef, useEffect} from 'react';
import {Animated, View} from 'react-native';

function FadeInView({children}) {
  const fadeAnim = useRef(new Animated.Value(0)).current;

  useEffect(() => {
    Animated.timing(fadeAnim, {
      toValue: 1,
      duration: 500,
      useNativeDriver: true,
    }).start();
  }, [fadeAnim]);

  return (
    <Animated.View style={{opacity: fadeAnim}}>
      {children}
    </Animated.View>
  );
}
```

### Animation Types

```tsx
// Timing - linear or eased animation
Animated.timing(value, {
  toValue: 1,
  duration: 300,
  easing: Easing.ease,
  useNativeDriver: true,
}).start();

// Spring - physics-based animation
Animated.spring(value, {
  toValue: 1,
  friction: 7,
  tension: 40,
  useNativeDriver: true,
}).start();

// Decay - starts with velocity, slows to stop
Animated.decay(value, {
  velocity: 0.5,
  deceleration: 0.997,
  useNativeDriver: true,
}).start();
```

### Composing Animations

```tsx
// Sequential
Animated.sequence([
  Animated.timing(opacity, {toValue: 1, duration: 200, useNativeDriver: true}),
  Animated.timing(translateY, {toValue: 0, duration: 300, useNativeDriver: true}),
]).start();

// Parallel
Animated.parallel([
  Animated.timing(opacity, {toValue: 1, duration: 300, useNativeDriver: true}),
  Animated.spring(scale, {toValue: 1, useNativeDriver: true}),
]).start();

// Stagger (parallel with delays)
Animated.stagger(100, [
  Animated.timing(item1, {toValue: 1, useNativeDriver: true}),
  Animated.timing(item2, {toValue: 1, useNativeDriver: true}),
  Animated.timing(item3, {toValue: 1, useNativeDriver: true}),
]).start();
```

### Interpolation

Map animated values to different ranges:

```tsx
const fadeAnim = useRef(new Animated.Value(0)).current;

// Map 0-1 to different output ranges
const translateY = fadeAnim.interpolate({
  inputRange: [0, 1],
  outputRange: [50, 0],
});

const backgroundColor = fadeAnim.interpolate({
  inputRange: [0, 1],
  outputRange: ['rgb(255,0,0)', 'rgb(0,255,0)'],
});

const rotation = fadeAnim.interpolate({
  inputRange: [0, 1],
  outputRange: ['0deg', '360deg'],
});
```

### Transform Animations

```tsx
<Animated.View
  style={{
    transform: [
      {scale: scaleAnim},
      {translateX: translateXAnim},
      {translateY: translateYAnim},
      {rotate: rotateAnim.interpolate({
        inputRange: [0, 1],
        outputRange: ['0deg', '360deg'],
      })},
    ],
  }}
/>
```

**Important:** Add `perspective` for 3D transforms on Android:

```tsx
transform: [
  {perspective: 1000},
  {rotateY: '45deg'},
]
```

### useNativeDriver

**Always use when possible** for smooth animations:

```tsx
Animated.timing(value, {
  toValue: 1,
  duration: 300,
  useNativeDriver: true,  // Runs on UI thread
}).start();
```

**Supported properties:**
- `opacity`
- `transform` (translate, scale, rotate, skew)

**Not supported (use JS driver):**
- Layout properties: `width`, `height`, `margin`, `padding`
- Colors
- `borderRadius`

### Animated.event

Connect animations to gestures/scroll:

```tsx
import {useAnimatedValue} from 'react-native';

function ScrollAnimation() {
  const scrollY = useAnimatedValue(0);

  return (
    <Animated.ScrollView
      onScroll={Animated.event(
        [{nativeEvent: {contentOffset: {y: scrollY}}}],
        {useNativeDriver: true}
      )}
      scrollEventThrottle={16}
    >
      <Animated.View
        style={{
          opacity: scrollY.interpolate({
            inputRange: [0, 100],
            outputRange: [1, 0],
          }),
        }}
      />
    </Animated.ScrollView>
  );
}
```

### PanResponder Example

```tsx
const pan = useRef(new Animated.ValueXY()).current;

const panResponder = useRef(
  PanResponder.create({
    onMoveShouldSetPanResponder: () => true,
    onPanResponderMove: Animated.event(
      [null, {dx: pan.x, dy: pan.y}],
      {useNativeDriver: false}  // Pan doesn't support native driver
    ),
    onPanResponderRelease: () => {
      Animated.spring(pan, {
        toValue: {x: 0, y: 0},
        useNativeDriver: true,
      }).start();
    },
  })
).current;

<Animated.View
  style={{transform: [{translateX: pan.x}, {translateY: pan.y}]}}
  {...panResponder.panHandlers}
/>
```

## LayoutAnimation

Simple way to animate layout changes:

```tsx
import {LayoutAnimation, UIManager, Platform} from 'react-native';

// Enable on Android
if (Platform.OS === 'android') {
  UIManager.setLayoutAnimationEnabledExperimental?.(true);
}

function ExpandableBox() {
  const [expanded, setExpanded] = useState(false);

  const toggle = () => {
    LayoutAnimation.configureNext(LayoutAnimation.Presets.easeInEaseOut);
    setExpanded(!expanded);
  };

  return (
    <TouchableOpacity onPress={toggle}>
      <View style={{height: expanded ? 200 : 100}} />
    </TouchableOpacity>
  );
}
```

### LayoutAnimation Presets

```tsx
LayoutAnimation.Presets.easeInEaseOut
LayoutAnimation.Presets.linear
LayoutAnimation.Presets.spring
```

**Limitation:** LayoutAnimation is "fire-and-forget" - it cannot be interrupted. Use Animated API for interruptible animations.

## Reanimated (Advanced)

For complex, gesture-driven animations, consider `react-native-reanimated`:

```shell
npm install react-native-reanimated
```

```tsx
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withSpring,
} from 'react-native-reanimated';

function Box() {
  const offset = useSharedValue(0);

  const animatedStyles = useAnimatedStyle(() => ({
    transform: [{translateX: offset.value}],
  }));

  return (
    <Animated.View style={[styles.box, animatedStyles]} />
  );
}
```

Reanimated runs animations on the UI thread with a more powerful API.
