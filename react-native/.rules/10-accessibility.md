# React Native: Accessibility

## Core Principles

React Native provides APIs for VoiceOver (iOS) and TalkBack (Android). Both platforms have different approaches, so implementations may vary.

## Essential Properties

### accessible

Makes an element discoverable by screen readers:

```tsx
<View accessible={true}>
  <Text>This view is accessible</Text>
</View>
```

By default, all touchable elements are accessible.

### accessibilityLabel

Provides a text description for screen readers:

```tsx
<TouchableOpacity
  accessible={true}
  accessibilityLabel="Submit form"
  onPress={handleSubmit}
>
  <Image source={require('./submit-icon.png')} />
</TouchableOpacity>
```

### accessibilityHint

Provides additional context about the result of an action:

```tsx
<TouchableOpacity
  accessible={true}
  accessibilityLabel="Delete item"
  accessibilityHint="Removes this item from your cart"
  onPress={handleDelete}
>
  <Text>Delete</Text>
</TouchableOpacity>
```

### accessibilityRole

Communicates the purpose of a component:

```tsx
<TouchableOpacity accessibilityRole="button" onPress={handlePress}>
  <Text>Press Me</Text>
</TouchableOpacity>

<View accessibilityRole="header">
  <Text>Section Title</Text>
</View>
```

Common roles:
- `button`, `link`, `image`, `text`
- `header`, `search`, `alert`
- `checkbox`, `radio`, `switch`
- `adjustable` (sliders)
- `menu`, `menuitem`, `tab`, `tablist`

### accessibilityState

Describes the current state of a component:

```tsx
<TouchableOpacity
  accessibilityRole="checkbox"
  accessibilityState={{checked: isChecked}}
  onPress={() => setIsChecked(!isChecked)}
>
  <Text>{isChecked ? '☑' : '☐'} Accept Terms</Text>
</TouchableOpacity>
```

State options:
- `disabled`: boolean
- `selected`: boolean
- `checked`: boolean | 'mixed'
- `busy`: boolean
- `expanded`: boolean

### accessibilityValue

For range-based components:

```tsx
<Slider
  accessibilityRole="adjustable"
  accessibilityValue={{
    min: 0,
    max: 100,
    now: volume,
    text: `${volume} percent`,
  }}
  value={volume}
  onValueChange={setVolume}
/>
```

## Platform-Specific Properties

### iOS Only

```tsx
<View
  accessibilityLanguage="es-ES"  // Language for reading
  accessibilityViewIsModal={true}  // Ignore siblings
  accessibilityElementsHidden={true}  // Hide from VoiceOver
/>
```

### Android Only

```tsx
<View
  accessibilityLiveRegion="polite"  // 'none', 'polite', 'assertive'
  importantForAccessibility="yes"  // 'auto', 'yes', 'no', 'no-hide-descendants'
/>
```

## ARIA-style Properties

React Native supports ARIA-like properties:

```tsx
<View
  aria-label="Submit button"
  aria-disabled={isDisabled}
  aria-checked={isChecked}
  aria-expanded={isExpanded}
  aria-hidden={false}
/>
```

## Accessibility Actions

Define custom actions for assistive technology:

```tsx
<View
  accessible={true}
  accessibilityActions={[
    {name: 'activate', label: 'Activate item'},
    {name: 'delete', label: 'Delete item'},
  ]}
  onAccessibilityAction={event => {
    switch (event.nativeEvent.actionName) {
      case 'activate':
        handleActivate();
        break;
      case 'delete':
        handleDelete();
        break;
    }
  }}
>
  <Text>List Item</Text>
</View>
```

Standard action names:
- `activate` - Double tap
- `increment` / `decrement` - Adjustable controls
- `escape` - iOS two-finger Z gesture
- `magicTap` - iOS double-tap with two fingers
- `longpress` - Android long press

## Form Labels (Android)

Associate labels with inputs:

```tsx
<View>
  <Text nativeID="emailLabel">Email Address</Text>
  <TextInput
    accessibilityLabel="Email input"
    accessibilityLabelledBy="emailLabel"
  />
</View>
```

## Checking Screen Reader Status

```tsx
import {AccessibilityInfo} from 'react-native';

useEffect(() => {
  const checkScreenReader = async () => {
    const enabled = await AccessibilityInfo.isScreenReaderEnabled();
    setScreenReaderEnabled(enabled);
  };

  checkScreenReader();

  const subscription = AccessibilityInfo.addEventListener(
    'screenReaderChanged',
    setScreenReaderEnabled
  );

  return () => subscription.remove();
}, []);
```

## Testing Accessibility

### iOS (VoiceOver)
1. Settings > Accessibility > VoiceOver
2. Or use Accessibility Shortcut (triple-click Home)

### Android (TalkBack)
1. Settings > Accessibility > TalkBack
2. Or via ADB:
```shell
# Enable
adb shell settings put secure enabled_accessibility_services com.google.android.marvin.talkback/com.google.android.marvin.talkback.TalkBackService

# Disable
adb shell settings put secure enabled_accessibility_services com.android.talkback/com.google.android.marvin.talkback.TalkBackService
```

## Best Practices

1. **Always provide accessibilityLabel** for images and icons
2. **Use semantic roles** to convey component purpose
3. **Group related content** - make parent `accessible={true}` to treat as single element
4. **Test with actual screen readers** - not just visual inspection
5. **Provide sufficient touch targets** - minimum 44x44 points
6. **Don't rely solely on color** - use text/icons for state
7. **Announce dynamic content** - use `accessibilityLiveRegion` on Android

```tsx
// Good: Grouped accessible element
<TouchableOpacity
  accessible={true}
  accessibilityLabel={`${item.title}, ${item.price}, ${item.inStock ? 'In stock' : 'Out of stock'}`}
>
  <Text>{item.title}</Text>
  <Text>{item.price}</Text>
  <Text>{item.inStock ? 'In stock' : 'Out of stock'}</Text>
</TouchableOpacity>
```
