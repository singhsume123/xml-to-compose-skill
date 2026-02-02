# Layout Conversions

## LinearLayout

### Vertical
```xml
<LinearLayout
    android:orientation="vertical"
    android:gravity="center">
```
```kotlin
Column(
    modifier = Modifier.fillMaxWidth(),
    horizontalAlignment = Alignment.CenterHorizontally
) { }
```

### Horizontal
```xml
<LinearLayout
    android:orientation="horizontal"
    android:gravity="center_vertical">
```
```kotlin
Row(
    modifier = Modifier.fillMaxWidth(),
    verticalAlignment = Alignment.CenterVertically
) { }
```

### Gravity Mappings
| XML gravity | Column (horizontalAlignment) | Row (verticalAlignment) |
|-------------|------------------------------|-------------------------|
| `center` | `CenterHorizontally` | `CenterVertically` |
| `start` / `left` | `Start` | - |
| `end` / `right` | `End` | - |
| `top` | - | `Top` |
| `bottom` | - | `Bottom` |

### Weight Distribution
```xml
<LinearLayout android:orientation="horizontal">
    <View android:layout_weight="1"/>
    <View android:layout_weight="2"/>
</LinearLayout>
```
```kotlin
Row(modifier = Modifier.fillMaxWidth()) {
    Box(modifier = Modifier.weight(1f))
    Box(modifier = Modifier.weight(2f))
}
```

## FrameLayout

```xml
<FrameLayout>
    <ImageView android:layout_gravity="center"/>
    <TextView android:layout_gravity="bottom|end"/>
</FrameLayout>
```
```kotlin
Box(modifier = Modifier.fillMaxSize()) {
    Image(
        painter = painterResource(R.drawable.image),
        contentDescription = null,
        modifier = Modifier.align(Alignment.Center)
    )
    Text(
        text = "Label",
        modifier = Modifier.align(Alignment.BottomEnd)
    )
}
```

### Layout Gravity Mappings
| XML layout_gravity | Compose Alignment |
|--------------------|-------------------|
| `center` | `Alignment.Center` |
| `top\|start` | `Alignment.TopStart` |
| `top\|center_horizontal` | `Alignment.TopCenter` |
| `top\|end` | `Alignment.TopEnd` |
| `center_vertical\|start` | `Alignment.CenterStart` |
| `center_vertical\|end` | `Alignment.CenterEnd` |
| `bottom\|start` | `Alignment.BottomStart` |
| `bottom\|center_horizontal` | `Alignment.BottomCenter` |
| `bottom\|end` | `Alignment.BottomEnd` |

## ConstraintLayout

For simple vertical/horizontal chains, prefer `Column`/`Row`. For complex constraints:

```kotlin
// Add: androidx.constraintlayout:constraintlayout-compose:1.0.1
ConstraintLayout(modifier = Modifier.fillMaxWidth()) {
    val (image, title, subtitle) = createRefs()
    
    Image(
        modifier = Modifier.constrainAs(image) {
            top.linkTo(parent.top, margin = 16.dp)
            start.linkTo(parent.start, margin = 16.dp)
        }
    )
    
    Text(
        modifier = Modifier.constrainAs(title) {
            top.linkTo(image.top)
            start.linkTo(image.end, margin = 12.dp)
            end.linkTo(parent.end, margin = 16.dp)
            width = Dimension.fillToConstraints
        }
    )
    
    Text(
        modifier = Modifier.constrainAs(subtitle) {
            top.linkTo(title.bottom, margin = 4.dp)
            start.linkTo(title.start)
        }
    )
}
```

### When to Use ConstraintLayout in Compose
- Complex overlapping layouts
- Circular positioning
- Barriers and guidelines
- Chains with specific spacing

### When to Use Column/Row Instead
- Simple vertical/horizontal lists
- Basic alignment needs
- Weighted distribution

## ScrollView

```xml
<ScrollView>
    <LinearLayout android:orientation="vertical">
        <!-- content -->
    </LinearLayout>
</ScrollView>
```
```kotlin
Column(
    modifier = Modifier
        .fillMaxSize()
        .verticalScroll(rememberScrollState())
) {
    // content
}
```

### Horizontal ScrollView
```xml
<HorizontalScrollView>
    <LinearLayout android:orientation="horizontal">
```
```kotlin
Row(
    modifier = Modifier.horizontalScroll(rememberScrollState())
) {
    // content
}
```

## NestedScrollView
```xml
<androidx.core.widget.NestedScrollView>
```
```kotlin
// Same as ScrollView - Compose handles nested scrolling automatically
Column(
    modifier = Modifier.verticalScroll(rememberScrollState())
) { }
```

## RecyclerView

### Vertical List
```xml
<androidx.recyclerview.widget.RecyclerView
    app:layoutManager="LinearLayoutManager"/>
```
```kotlin
LazyColumn {
    items(dataList) { item ->
        ItemRow(item = item)
    }
}
```

### Horizontal List
```xml
<RecyclerView
    app:layoutManager="LinearLayoutManager"
    android:orientation="horizontal"/>
```
```kotlin
LazyRow {
    items(dataList) { item ->
        ItemCard(item = item)
    }
}
```

### Grid
```xml
<RecyclerView
    app:layoutManager="GridLayoutManager"
    app:spanCount="2"/>
```
```kotlin
LazyVerticalGrid(
    columns = GridCells.Fixed(2),
    contentPadding = PaddingValues(16.dp),
    horizontalArrangement = Arrangement.spacedBy(8.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp)
) {
    items(dataList) { item ->
        GridItem(item = item)
    }
}
```

### With Headers and Footers
```kotlin
LazyColumn {
    item { HeaderSection() }
    
    items(dataList) { item ->
        ItemRow(item = item)
    }
    
    item { FooterSection() }
}
```

### With Item Types (ViewHolder types)
```kotlin
LazyColumn {
    items(dataList) { item ->
        when (item) {
            is HeaderItem -> HeaderRow(item)
            is ContentItem -> ContentRow(item)
            is AdItem -> AdBanner(item)
        }
    }
}
```

## ViewPager2

```xml
<androidx.viewpager2.widget.ViewPager2/>
```
```kotlin
// foundation library (recommended)
val pagerState = rememberPagerState { pageCount }

HorizontalPager(state = pagerState) { page ->
    PageContent(pageIndex = page)
}

// With indicators
Row(
    Modifier.fillMaxWidth(),
    horizontalArrangement = Arrangement.Center
) {
    repeat(pageCount) { index ->
        val color = if (pagerState.currentPage == index) 
            Color.DarkGray else Color.LightGray
        Box(
            modifier = Modifier
                .padding(4.dp)
                .size(8.dp)
                .clip(CircleShape)
                .background(color)
        )
    }
}
```

## CoordinatorLayout + AppBarLayout

```xml
<CoordinatorLayout>
    <AppBarLayout>
        <CollapsingToolbarLayout>
            <Toolbar/>
        </CollapsingToolbarLayout>
    </AppBarLayout>
    <NestedScrollView app:layout_behavior="...">
```
```kotlin
val scrollBehavior = TopAppBarDefaults.exitUntilCollapsedScrollBehavior()

Scaffold(
    modifier = Modifier.nestedScroll(scrollBehavior.nestedScrollConnection),
    topBar = {
        LargeTopAppBar(
            title = { Text("Title") },
            scrollBehavior = scrollBehavior
        )
    }
) { padding ->
    LazyColumn(
        modifier = Modifier.padding(padding)
    ) {
        // content
    }
}
```

## include / merge

```xml
<include layout="@layout/toolbar"/>
```
```kotlin
// Extract to composable function
@Composable
fun MyToolbar() { ... }

// Use directly
Column {
    MyToolbar()
    Content()
}
```

## ViewStub

```xml
<ViewStub
    android:id="@+id/stub"
    android:layout="@layout/heavy_view"/>
```
```kotlin
// Use conditional composition
var showHeavyContent by remember { mutableStateOf(false) }

if (showHeavyContent) {
    HeavyContent()
}
```
