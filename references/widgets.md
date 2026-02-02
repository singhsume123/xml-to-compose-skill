# Widget Conversions

## TextView

### Basic
```xml
<TextView
    android:text="Hello"
    android:textSize="16sp"
    android:textColor="@color/primary"
    android:textStyle="bold|italic"
    android:maxLines="2"
    android:ellipsize="end"/>
```
```kotlin
Text(
    text = "Hello",
    fontSize = 16.sp,
    color = MaterialTheme.colorScheme.primary,
    fontWeight = FontWeight.Bold,
    fontStyle = FontStyle.Italic,
    maxLines = 2,
    overflow = TextOverflow.Ellipsis
)
```

### Text Style Mappings
| XML textStyle | Compose |
|---------------|---------|
| `bold` | `fontWeight = FontWeight.Bold` |
| `italic` | `fontStyle = FontStyle.Italic` |
| `bold\|italic` | Both parameters |
| `normal` | Default (omit) |

### Text Appearance
```xml
<TextView android:textAppearance="?attr/textAppearanceHeadlineLarge"/>
```
```kotlin
Text(
    text = "Headline",
    style = MaterialTheme.typography.headlineLarge
)
```

### Spannable / HTML Text
```xml
<TextView android:text="@string/terms_html"/>
<!-- where terms_html = "<b>Bold</b> and <i>italic</i>" -->
```
```kotlin
Text(
    text = buildAnnotatedString {
        withStyle(SpanStyle(fontWeight = FontWeight.Bold)) {
            append("Bold")
        }
        append(" and ")
        withStyle(SpanStyle(fontStyle = FontStyle.Italic)) {
            append("italic")
        }
    }
)
```

### Clickable Text (Links)
```kotlin
val annotatedString = buildAnnotatedString {
    append("Read our ")
    pushStringAnnotation(tag = "URL", annotation = "https://example.com/terms")
    withStyle(SpanStyle(color = Color.Blue, textDecoration = TextDecoration.Underline)) {
        append("Terms of Service")
    }
    pop()
}

ClickableText(
    text = annotatedString,
    onClick = { offset ->
        annotatedString.getStringAnnotations(tag = "URL", start = offset, end = offset)
            .firstOrNull()?.let { annotation ->
                // Handle click: open annotation.item
            }
    }
)
```

## EditText / TextInputLayout

### Basic EditText
```xml
<EditText
    android:hint="Enter email"
    android:inputType="textEmailAddress"
    android:maxLength="50"/>
```
```kotlin
var text by remember { mutableStateOf("") }

OutlinedTextField(
    value = text,
    onValueChange = { if (it.length <= 50) text = it },
    label = { Text("Enter email") },
    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Email),
    singleLine = true
)
```

### TextInputLayout with Password Toggle
```xml
<TextInputLayout
    android:hint="Password"
    app:endIconMode="password_toggle">
    <TextInputEditText android:inputType="textPassword"/>
</TextInputLayout>
```
```kotlin
var password by remember { mutableStateOf("") }
var passwordVisible by remember { mutableStateOf(false) }

OutlinedTextField(
    value = password,
    onValueChange = { password = it },
    label = { Text("Password") },
    singleLine = true,
    visualTransformation = if (passwordVisible) 
        VisualTransformation.None else PasswordVisualTransformation(),
    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Password),
    trailingIcon = {
        IconButton(onClick = { passwordVisible = !passwordVisible }) {
            Icon(
                imageVector = if (passwordVisible) 
                    Icons.Default.Visibility else Icons.Default.VisibilityOff,
                contentDescription = if (passwordVisible) "Hide password" else "Show password"
            )
        }
    }
)
```

### Input Type Mappings
| XML inputType | Compose KeyboardType |
|---------------|---------------------|
| `text` | `KeyboardType.Text` |
| `textEmailAddress` | `KeyboardType.Email` |
| `textPassword` | `KeyboardType.Password` |
| `number` | `KeyboardType.Number` |
| `numberDecimal` | `KeyboardType.Decimal` |
| `phone` | `KeyboardType.Phone` |
| `textUri` | `KeyboardType.Uri` |

### IME Options
| XML imeOptions | Compose ImeAction |
|----------------|-------------------|
| `actionDone` | `ImeAction.Done` |
| `actionNext` | `ImeAction.Next` |
| `actionSearch` | `ImeAction.Search` |
| `actionSend` | `ImeAction.Send` |
| `actionGo` | `ImeAction.Go` |

```kotlin
OutlinedTextField(
    keyboardOptions = KeyboardOptions(imeAction = ImeAction.Search),
    keyboardActions = KeyboardActions(
        onSearch = { /* handle search */ }
    )
)
```

## ImageView

### Local Resource
```xml
<ImageView
    android:src="@drawable/icon"
    android:scaleType="centerCrop"
    android:contentDescription="@string/icon_desc"/>
```
```kotlin
Image(
    painter = painterResource(R.drawable.icon),
    contentDescription = stringResource(R.string.icon_desc),
    contentScale = ContentScale.Crop,
    modifier = Modifier.fillMaxWidth()
)
```

### Scale Type Mappings
| XML scaleType | Compose ContentScale |
|---------------|---------------------|
| `centerCrop` | `ContentScale.Crop` |
| `centerInside` | `ContentScale.Inside` |
| `fitCenter` | `ContentScale.Fit` |
| `fitXY` | `ContentScale.FillBounds` |
| `center` | `ContentScale.None` |

### Remote Image (Coil)
```kotlin
// Add: io.coil-kt:coil-compose:2.x
AsyncImage(
    model = ImageRequest.Builder(LocalContext.current)
        .data(imageUrl)
        .crossfade(true)
        .build(),
    contentDescription = "Image description",
    contentScale = ContentScale.Crop,
    modifier = Modifier
        .fillMaxWidth()
        .height(200.dp)
)
```

### Placeholder and Error
```kotlin
AsyncImage(
    model = imageUrl,
    contentDescription = null,
    placeholder = painterResource(R.drawable.placeholder),
    error = painterResource(R.drawable.error),
    contentScale = ContentScale.Crop
)
```

## Button

### Basic
```xml
<Button
    android:text="Submit"
    android:enabled="false"/>
```
```kotlin
Button(
    onClick = { /* action */ },
    enabled = false
) {
    Text("Submit")
}
```

### Button Variants
| XML Style | Compose |
|-----------|---------|
| Default / Filled | `Button` |
| `Widget.Material3.Button.OutlinedButton` | `OutlinedButton` |
| `Widget.Material3.Button.TextButton` | `TextButton` |
| `Widget.Material3.Button.ElevatedButton` | `ElevatedButton` |
| `Widget.Material3.Button.TonalButton` | `FilledTonalButton` |

### Icon Button
```xml
<ImageButton android:src="@drawable/ic_favorite"/>
```
```kotlin
IconButton(onClick = { }) {
    Icon(
        imageVector = Icons.Default.Favorite,
        contentDescription = "Favorite"
    )
}
```

### Button with Icon
```kotlin
Button(onClick = { }) {
    Icon(
        imageVector = Icons.Default.Add,
        contentDescription = null,
        modifier = Modifier.size(18.dp)
    )
    Spacer(modifier = Modifier.width(8.dp))
    Text("Add Item")
}
```

### FloatingActionButton
```xml
<FloatingActionButton android:src="@drawable/ic_add"/>
```
```kotlin
FloatingActionButton(onClick = { }) {
    Icon(Icons.Default.Add, contentDescription = "Add")
}
```

## CheckBox

```xml
<CheckBox
    android:checked="true"
    android:text="Accept terms"/>
```
```kotlin
var checked by remember { mutableStateOf(true) }

Row(
    verticalAlignment = Alignment.CenterVertically,
    modifier = Modifier.clickable { checked = !checked }
) {
    Checkbox(
        checked = checked,
        onCheckedChange = { checked = it }
    )
    Spacer(modifier = Modifier.width(8.dp))
    Text("Accept terms")
}
```

## RadioButton / RadioGroup

```xml
<RadioGroup android:orientation="vertical">
    <RadioButton android:text="Option 1"/>
    <RadioButton android:text="Option 2"/>
</RadioGroup>
```
```kotlin
var selectedOption by remember { mutableStateOf("Option 1") }
val options = listOf("Option 1", "Option 2")

Column {
    options.forEach { option ->
        Row(
            verticalAlignment = Alignment.CenterVertically,
            modifier = Modifier
                .fillMaxWidth()
                .clickable { selectedOption = option }
                .padding(vertical = 8.dp)
        ) {
            RadioButton(
                selected = (option == selectedOption),
                onClick = { selectedOption = option }
            )
            Spacer(modifier = Modifier.width(8.dp))
            Text(option)
        }
    }
}
```

## Switch

```xml
<Switch
    android:checked="true"
    android:text="Enable notifications"/>
```
```kotlin
var checked by remember { mutableStateOf(true) }

Row(
    verticalAlignment = Alignment.CenterVertically,
    modifier = Modifier.fillMaxWidth()
) {
    Text(
        text = "Enable notifications",
        modifier = Modifier.weight(1f)
    )
    Switch(
        checked = checked,
        onCheckedChange = { checked = it }
    )
}
```

## ProgressBar

### Indeterminate Circular
```xml
<ProgressBar style="@android:style/Widget.ProgressBar"/>
```
```kotlin
CircularProgressIndicator()
```

### Indeterminate Linear
```xml
<ProgressBar style="@android:style/Widget.ProgressBar.Horizontal"
    android:indeterminate="true"/>
```
```kotlin
LinearProgressIndicator()
```

### Determinate
```xml
<ProgressBar
    style="@android:style/Widget.ProgressBar.Horizontal"
    android:progress="75"
    android:max="100"/>
```
```kotlin
LinearProgressIndicator(progress = { 0.75f })
// or
CircularProgressIndicator(progress = { 0.75f })
```

## SeekBar / Slider

```xml
<SeekBar
    android:max="100"
    android:progress="50"/>
```
```kotlin
var sliderValue by remember { mutableFloatStateOf(0.5f) }

Slider(
    value = sliderValue,
    onValueChange = { sliderValue = it },
    valueRange = 0f..1f
)
```

### Discrete Slider (with steps)
```kotlin
Slider(
    value = sliderValue,
    onValueChange = { sliderValue = it },
    valueRange = 0f..100f,
    steps = 9 // Creates 10 discrete values
)
```

## CardView

```xml
<androidx.cardview.widget.CardView
    app:cardCornerRadius="8dp"
    app:cardElevation="4dp"
    app:cardBackgroundColor="@color/surface">
```
```kotlin
Card(
    shape = RoundedCornerShape(8.dp),
    colors = CardDefaults.cardColors(
        containerColor = MaterialTheme.colorScheme.surface
    ),
    elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
) {
    // content
}
```

### Clickable Card
```kotlin
Card(
    onClick = { /* action */ },
    modifier = Modifier.fillMaxWidth()
) {
    // content
}
```

## Chip / ChipGroup

```xml
<com.google.android.material.chip.Chip
    android:text="Tag"
    style="@style/Widget.Material3.Chip.Filter"/>
```
```kotlin
// Filter Chip (toggleable)
var selected by remember { mutableStateOf(false) }

FilterChip(
    selected = selected,
    onClick = { selected = !selected },
    label = { Text("Tag") }
)

// Suggestion/Input Chip
SuggestionChip(
    onClick = { },
    label = { Text("Suggestion") }
)

// Assist Chip (with icon)
AssistChip(
    onClick = { },
    label = { Text("Assist") },
    leadingIcon = {
        Icon(Icons.Default.Star, contentDescription = null)
    }
)
```

## Toolbar / AppBar

```xml
<com.google.android.material.appbar.MaterialToolbar
    android:title="Screen Title"
    app:navigationIcon="@drawable/ic_back"/>
```
```kotlin
TopAppBar(
    title = { Text("Screen Title") },
    navigationIcon = {
        IconButton(onClick = { /* navigate back */ }) {
            Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Back")
        }
    },
    actions = {
        IconButton(onClick = { }) {
            Icon(Icons.Default.MoreVert, contentDescription = "Menu")
        }
    }
)
```

## BottomNavigationView

```xml
<BottomNavigationView
    app:menu="@menu/bottom_nav"/>
```
```kotlin
var selectedItem by remember { mutableIntStateOf(0) }
val items = listOf("Home", "Search", "Profile")
val icons = listOf(Icons.Default.Home, Icons.Default.Search, Icons.Default.Person)

NavigationBar {
    items.forEachIndexed { index, item ->
        NavigationBarItem(
            icon = { Icon(icons[index], contentDescription = item) },
            label = { Text(item) },
            selected = selectedItem == index,
            onClick = { selectedItem = index }
        )
    }
}
```

## TabLayout + ViewPager

```xml
<TabLayout app:tabMode="fixed"/>
<ViewPager2/>
```
```kotlin
val pagerState = rememberPagerState { tabTitles.size }
val coroutineScope = rememberCoroutineScope()

Column {
    TabRow(selectedTabIndex = pagerState.currentPage) {
        tabTitles.forEachIndexed { index, title ->
            Tab(
                selected = pagerState.currentPage == index,
                onClick = {
                    coroutineScope.launch {
                        pagerState.animateScrollToPage(index)
                    }
                },
                text = { Text(title) }
            )
        }
    }
    
    HorizontalPager(state = pagerState) { page ->
        TabContent(page)
    }
}
```

## Divider

```xml
<View
    android:layout_width="match_parent"
    android:layout_height="1dp"
    android:background="@color/divider"/>
```
```kotlin
HorizontalDivider()
// or
HorizontalDivider(
    thickness = 1.dp,
    color = MaterialTheme.colorScheme.outlineVariant
)
```

## Space

```xml
<Space
    android:layout_width="match_parent"
    android:layout_height="16dp"/>
```
```kotlin
Spacer(modifier = Modifier.height(16.dp))
// or for horizontal
Spacer(modifier = Modifier.width(16.dp))
```
