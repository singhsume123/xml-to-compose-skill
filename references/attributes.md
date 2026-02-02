# Attribute to Modifier Mappings

## Dimensions

| XML Attribute | Compose Modifier |
|---------------|------------------|
| `layout_width="match_parent"` | `Modifier.fillMaxWidth()` |
| `layout_height="match_parent"` | `Modifier.fillMaxHeight()` |
| `layout_width="wrap_content"` | Default (no modifier needed) |
| `layout_height="wrap_content"` | Default (no modifier needed) |
| `layout_width="100dp"` | `Modifier.width(100.dp)` |
| `layout_height="100dp"` | `Modifier.height(100.dp)` |
| `layout_width="0dp"` (with weight) | `Modifier.weight(1f)` |
| `minWidth="48dp"` | `Modifier.defaultMinSize(minWidth = 48.dp)` |
| `minHeight="48dp"` | `Modifier.defaultMinSize(minHeight = 48.dp)` |
| `maxWidth="200dp"` | `Modifier.widthIn(max = 200.dp)` |
| `maxHeight="200dp"` | `Modifier.heightIn(max = 200.dp)` |

### Size Shortcuts
```kotlin
// Square
Modifier.size(48.dp)

// Fixed width and height
Modifier.size(width = 100.dp, height = 50.dp)

// Fill both dimensions
Modifier.fillMaxSize()

// Fill with fraction
Modifier.fillMaxWidth(0.8f)  // 80% of parent width
```

## Spacing

### Padding
| XML | Compose |
|-----|---------|
| `padding="16dp"` | `Modifier.padding(16.dp)` |
| `paddingStart="8dp"` | `Modifier.padding(start = 8.dp)` |
| `paddingEnd="8dp"` | `Modifier.padding(end = 8.dp)` |
| `paddingTop="8dp"` | `Modifier.padding(top = 8.dp)` |
| `paddingBottom="8dp"` | `Modifier.padding(bottom = 8.dp)` |
| `paddingHorizontal="16dp"` | `Modifier.padding(horizontal = 16.dp)` |
| `paddingVertical="8dp"` | `Modifier.padding(vertical = 8.dp)` |

### Margin
**Important:** Compose has no margin concept. Use these alternatives:

```xml
<!-- XML: margin between siblings -->
<View android:layout_marginTop="16dp"/>
```
```kotlin
// Option 1: Spacer between items
Column {
    Text("First")
    Spacer(modifier = Modifier.height(16.dp))
    Text("Second")
}

// Option 2: Arrangement spacing
Column(verticalArrangement = Arrangement.spacedBy(16.dp)) {
    Text("First")
    Text("Second")
}

// Option 3: Padding on parent
Box(modifier = Modifier.padding(16.dp)) {
    Content()
}
```

### Arrangement Patterns
```kotlin
// Even spacing between all children
Column(verticalArrangement = Arrangement.spacedBy(8.dp))
Row(horizontalArrangement = Arrangement.spacedBy(8.dp))

// Space at edges too
Column(verticalArrangement = Arrangement.SpaceEvenly)
Column(verticalArrangement = Arrangement.SpaceAround)
Column(verticalArrangement = Arrangement.SpaceBetween)
```

## Background & Shape

### Solid Background
```xml
<View android:background="@color/surface"/>
```
```kotlin
Modifier.background(MaterialTheme.colorScheme.surface)
```

### Drawable Background with Shape
```xml
<!-- drawable/rounded_background.xml -->
<shape android:shape="rectangle">
    <corners android:radius="8dp"/>
    <solid android:color="@color/surface"/>
</shape>
```
```kotlin
Modifier
    .clip(RoundedCornerShape(8.dp))
    .background(MaterialTheme.colorScheme.surface)
```

### Shape Types
| XML Shape | Compose Shape |
|-----------|---------------|
| `rectangle` with `corners` | `RoundedCornerShape(8.dp)` |
| `oval` | `CircleShape` or `RoundedCornerShape(50)` |
| `rectangle` (no corners) | `RectangleShape` |

### Individual Corner Radii
```xml
<corners
    android:topLeftRadius="8dp"
    android:topRightRadius="8dp"
    android:bottomLeftRadius="0dp"
    android:bottomRightRadius="0dp"/>
```
```kotlin
RoundedCornerShape(
    topStart = 8.dp,
    topEnd = 8.dp,
    bottomStart = 0.dp,
    bottomEnd = 0.dp
)
```

### Gradient Background
```xml
<shape>
    <gradient
        android:startColor="@color/start"
        android:endColor="@color/end"
        android:type="linear"/>
</shape>
```
```kotlin
Modifier.background(
    brush = Brush.linearGradient(
        colors = listOf(Color.Red, Color.Blue)
    )
)
```

## Border / Stroke

```xml
<shape>
    <stroke
        android:width="1dp"
        android:color="@color/outline"/>
    <corners android:radius="8dp"/>
</shape>
```
```kotlin
Modifier.border(
    width = 1.dp,
    color = MaterialTheme.colorScheme.outline,
    shape = RoundedCornerShape(8.dp)
)
```

## Elevation / Shadow

```xml
<View android:elevation="4dp"/>
```
```kotlin
// For Card, Surface, etc.
Card(
    elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
)

// Generic shadow
Modifier.shadow(
    elevation = 4.dp,
    shape = RoundedCornerShape(8.dp)
)
```

## Visibility

| XML | Compose |
|-----|---------|
| `visibility="visible"` | Default (include in composition) |
| `visibility="gone"` | Don't include in composition |
| `visibility="invisible"` | `Modifier.alpha(0f)` (still takes space) |

```kotlin
// GONE equivalent - conditional composition
if (isVisible) {
    Text("This text can be removed entirely")
}

// INVISIBLE equivalent - hidden but takes space
Text(
    text = "This text is invisible",
    modifier = Modifier.alpha(if (isVisible) 1f else 0f)
)
```

## Click & Touch

### Basic Click
```xml
<View android:clickable="true"/>
```
```kotlin
Modifier.clickable { onClick() }
```

### Click with Ripple
```kotlin
Modifier.clickable(
    interactionSource = remember { MutableInteractionSource() },
    indication = rememberRipple()
) { onClick() }
```

### Click without Ripple
```kotlin
Modifier.clickable(
    interactionSource = remember { MutableInteractionSource() },
    indication = null
) { onClick() }
```

### Long Press
```kotlin
Modifier.combinedClickable(
    onClick = { },
    onLongClick = { }
)
```

### Disable Touch
```xml
<View android:clickable="false"/>
```
```kotlin
Modifier.clickable(enabled = false) { }
```

## Alpha / Opacity

```xml
<View android:alpha="0.5"/>
```
```kotlin
Modifier.alpha(0.5f)
```

## Rotation

```xml
<View android:rotation="45"/>
```
```kotlin
Modifier.rotate(45f)
```

## Scale

```xml
<View 
    android:scaleX="1.5"
    android:scaleY="1.5"/>
```
```kotlin
Modifier.scale(1.5f)
// or different x/y
Modifier.scale(scaleX = 1.5f, scaleY = 1.0f)
```

## Translation

```xml
<View
    android:translationX="10dp"
    android:translationY="10dp"/>
```
```kotlin
Modifier.offset(x = 10.dp, y = 10.dp)
```

## Accessibility

### Content Description
```xml
<ImageView android:contentDescription="@string/desc"/>
```
```kotlin
// On Image directly
Image(
    contentDescription = stringResource(R.string.desc)
)

// On any composable
Modifier.semantics { 
    contentDescription = "Description"
}
```

### Heading
```xml
<TextView android:accessibilityHeading="true"/>
```
```kotlin
Modifier.semantics { heading() }
```

### Hide from Accessibility
```xml
<View android:importantForAccessibility="no"/>
```
```kotlin
Modifier.semantics { invisibleToUser() }
// or clearAndSetSemantics { } to clear children too
```

## Resource References

### Strings
```xml
android:text="@string/hello"
```
```kotlin
Text(text = stringResource(R.string.hello))

// With arguments
Text(text = stringResource(R.string.greeting, userName))
```

### Dimensions
```xml
android:padding="@dimen/spacing_medium"
```
```kotlin
Modifier.padding(dimensionResource(R.dimen.spacing_medium))
```

### Colors
```xml
android:textColor="@color/primary"
```
```kotlin
// Prefer theme colors
color = MaterialTheme.colorScheme.primary

// Or resource color
color = colorResource(R.color.primary)
```

### Drawables
```xml
android:src="@drawable/icon"
```
```kotlin
Image(painter = painterResource(R.drawable.icon))
```

## Modifier Order Reference

Order matters! Apply modifiers in this sequence for predictable results:

```kotlin
Modifier
    // 1. Interactions (affects what area is clickable)
    .clickable { }
    
    // 2. Outer padding (space outside background)
    .padding(16.dp)
    
    // 3. Size constraints
    .fillMaxWidth()
    .height(48.dp)
    
    // 4. Visual decoration
    .clip(RoundedCornerShape(8.dp))
    .background(Color.White)
    .border(1.dp, Color.Gray, RoundedCornerShape(8.dp))
    
    // 5. Inner padding (space inside background)
    .padding(horizontal = 12.dp)
```

### Common Modifier Order Mistakes

```kotlin
// ❌ Wrong: padding before background
Modifier
    .padding(16.dp)
    .background(Color.Red)
// Result: Red background with no padding visible

// ✅ Correct: background before padding
Modifier
    .background(Color.Red)
    .padding(16.dp)
// Result: Red background with 16dp padding inside
```

```kotlin
// ❌ Wrong: clickable after padding
Modifier
    .padding(16.dp)
    .clickable { }
// Result: Only inner content is clickable

// ✅ Correct: clickable before padding
Modifier
    .clickable { }
    .padding(16.dp)
// Result: Entire padded area is clickable
```
