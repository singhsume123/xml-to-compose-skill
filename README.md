# XML to Compose Converter Skill

A Claude skill that converts Android XML layouts to idiomatic Jetpack Compose code.

## Features

- **Layout conversions** — LinearLayout, ConstraintLayout, FrameLayout, RecyclerView, ViewPager2
- **Widget mappings** — TextView, EditText, ImageView, Button, CardView, and 20+ more
- **Attribute translations** — Dimensions, padding, backgrounds, shapes, visibility
- **Material 3 output** — Uses latest Material Design components
- **Best practices** — Proper modifier ordering, state hoisting, preview functions

## Installation

## Installation

### Global (all projects)

1. Clone the skill:
```bash
   git clone https://github.com/singhsume123/xml-to-compose-skill.git ~/.claude/skills/xml-to-compose-skill
```

2. Verify:
```bash
   ls ~/.claude/skills/xml-to-compose-skill/SKILL.md
```

### Project-level (single project)

1. Navigate to your project:
```bash
   cd /path/to/your/project
```

2. Clone the skill:
```bash
   git clone https://github.com/singhsume123/xml-to-compose-skill.git .claude/skills/xml-to-compose-skill
```

## Updating
```bash
cd ~/.claude/skills/xml-to-compose-skill
git pull
```

## Usage

Ask Claude:
- "Convert this XML layout to Compose"
- "Migrate my login screen from XML to Compose"
- "What's the Compose equivalent of RecyclerView?"
- "Help me convert this ConstraintLayout to Compose"

## Example

**Input XML:**
```xml
<LinearLayout
    android:orientation="vertical"
    android:padding="16dp">
    <TextView android:text="Hello" android:textStyle="bold"/>
    <Button android:text="Click me"/>
</LinearLayout>
```

**Output Compose:**
```kotlin
@Composable
fun MyScreen(
    onButtonClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    Column(modifier = modifier.padding(16.dp)) {
        Text(
            text = "Hello",
            fontWeight = FontWeight.Bold
        )
        Button(onClick = onButtonClick) {
            Text("Click me")
        }
    }
}
```

## File Structure

```
xml-to-compose/
├── SKILL.md              # Core conversion rules
├── references/
│   ├── layouts.md        # Layout mappings (Column, Row, Box, LazyColumn...)
│   ├── widgets.md        # Widget mappings (Text, TextField, Image...)
│   └── attributes.md     # Attribute → Modifier mappings
└── assets/
    └── examples/         # Test XML files
```

## Supported Conversions

### Layouts
| XML | Compose |
|-----|---------|
| LinearLayout (vertical) | Column |
| LinearLayout (horizontal) | Row |
| FrameLayout | Box |
| ConstraintLayout | Column/Row or ConstraintLayout |
| ScrollView | Column + verticalScroll() |
| RecyclerView | LazyColumn / LazyRow |
| ViewPager2 | HorizontalPager |

### Widgets
| XML | Compose |
|-----|---------|
| TextView | Text |
| EditText | TextField / OutlinedTextField |
| Button | Button / OutlinedButton / TextButton |
| ImageView | Image / AsyncImage |
| CheckBox | Checkbox |
| Switch | Switch |
| ProgressBar | CircularProgressIndicator |
| CardView | Card |
| RecyclerView | LazyColumn |

## Contributing

Found a missing conversion pattern? Open an issue or PR!

## License

MIT
