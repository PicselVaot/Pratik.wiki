# Module `color`

```python
import pratik.color
```

This script defines a [Color class](https://github.com/LassaInora/Pratik/wiki/Class-Color) that provides flexible color 
manipulation in Python. It includes methods to create colors from various standard formats (RGB, HSV, HSL, hexadecimal) 
and offers tools to convert, represent, and analyze those colors.  
The main purpose of this script is to help with tasks that require converting between color formats, displaying color
values in readable ways, and accessing key color properties like hue, saturation, and lightness. It can be useful in
areas like design, visualization, image processing, or any interface that needs to handle colors dynamically.

# Class `Color`

```python
from pratik.color import Color
```

The Color class helps you create and convert colors using different formats like RGB, HSV, HSL, and hexadecimal. It 
stores all colors in a normalized RGB format (numbers between 0.0 and 1.0).

## Constructor

```python
from pratik.color import Color

color = Color(1.0, 0.0, 0.0)  # Red
```

Creates a color using Red, Green, and Blue (RGB) values from 0.0 to 1.0.

* `r`: Red value (0.0 = none, 1.0 = full)
* `g`: Green value (0.0 = none, 1.0 = full)
* `b`: Blue value (0.0 = none, 1.0 = full)

## Static Methods (Alternative Constructors)

These methods allow you to create a Color using other color models.

### Color.by_hsv(h, s, v)

```python
from pratik.color import Color

color = Color.by_hsv(0.33, 1.0, 1.0)  # Bright green
```

Creates a color from HSV (Hue, Saturation, Value).

* `h` (Hue): 0.0 to 1.0 (where 0 = red, 1/3 = green, 2/3 = blue)
* `s` (Saturation): 0.0 = gray, 1.0 = full color
* `v` (Value): 0.0 = black, 1.0 = full brightness

### Color.by_hsl(h, s, l)

```python
from pratik.color import Color

color = Color.by_hsl(0.66, 1.0, 0.5)  # Normal blue
```

Creates a color from HSL (Hue, Saturation, Lightness).

* `h` (Hue): 0.0 to 1.0 (where 0 = red, 1/3 = green, 2/3 = blue)
* `s` (Saturation): 0.0 = gray, 1.0 = full color
* `l`: (Lightness): 0.0 = black, 0.5 = normal, 1.0 = white

### Color.by_rgb255(r, g, b)

```python
from pratik.color import Color

color = Color.by_rgb255(255, 0, 255)  # Magenta
```

Creates a color from standard RGB values (0 to 255).

* `r`: Red value (0 = none, 255 = full)
* `g`: Green value (0 = none, 255 = full)
* `b`: Blue value (0 = none, 255 = full)

### Color.by_hexadecimal(hex)

```python
from pratik.color import Color

color = Color.by_hexadecimal("#FF0000")  # Red
```

Creates a color from a hex string (like in HTML/CSS).

* `hex`: Hexadecimal value

> * #000000 = black
> * #FF0000 = red
> * #00FF00 = green
> * #0000FF = blue
> * #FFFFFF = white

## Magic Methods (Advanced but simple use)

### str(color)

```python
from pratik.color import Color

print(str(Color(1.0, 0.5, 0)))
```

```python_repl
>>> (255, 128, 0)
```

Shows RGB values as integers between 0–255

### int(color)

```python
from pratik.color import Color

print(int(Color.by_hexadecimal("#00FF00")))
```

```python_repl
>>> 65280
```

Shows an integer representation of the color as a single number.

## Properties

### RGB Info

```python
from pratik.color import Color

color = Color(0.5, 0.5, 0.5)
print(color.red255)
```

```python_repl
>>> 128
```

These show the red, green, and blue parts from 0 to 255.

* `color.red255` → Red component
* `color.green255` → Green component
* `color.blue255` → Blue component

### Hexadecimal Info

```python
from pratik.color import Color

color = Color(0.5, 0.5, 0.5)
print(color.hexadecimal)
```

```python_repl
>>> #808080
```

These show the hex representation like #808080.

* `color.hexadecimal` → Hexadecimal value

### Color Science Properties

#### • `color.max`, `color.min`

```python
from pratik.color import Color

color = Color(0.9, 0.6, 0.3)  # a warm orange
print(color.max)  # (Red is strongest)
print(color.min)  # (Blue is weakest)
```

```python_repl
>>> 0.9
>>> 0.3
```

These return the highest and lowest of the Red, Green, Blue (RGB) values.
They help determine how bright or dark a color is.

#### • `color.range` or `color.chroma`

```python
from pratik.color import Color

gray = Color(0.5, 0.5, 0.5)
print(gray.range)     # no color, gray

warm = Color(0.8, 0.5, 0.4)
print(warm.range)     # 0.8 - 0.4 = 0.4 → moderately vivid

orange = Color(1.0, 0.5, 0.0)
print(orange.range)   # 1.0 - 0.0 = 1.0 → vivid
```

```python_repl
>>> 0.0
>>> 0.4
>>> 1.0
```

Shows how strong or vivid the color is — calculated as max - min.

* If all three RGB values are equal, range = 0 → it's a shade of gray.
* If one is much higher than the others, the range is large → vivid color.

#### • `color.value`

```python
from pratik.color import Color

color = Color(0.2, 0.7, 0.4)
print(color.value)  # (green is the brightest)
```

```python_repl
>>> 0.7
```

The brightness of the color in the HSV model.
It's just the highest RGB channel.

#### • `color.lightness`

```python
from pratik.color import Color

color = Color(0.2, 0.8, 0.2)  # bright green
print(color.lightness)  # (0.8 + 0.2)/2 = 0.5 → medium lightness

color = Color(0.1, 0.1, 0.1)  # dark gray
print(color.lightness)  # dark
```

```python_repl
>>> 0.5
>>> 0.1
```

The average of max and min.
It gives the brightness used in HSL.

* 0 = black
* 0.5 = medium
* 1 = white

#### • `color.hue`

```python
from pratik.color import Color

color = Color(1.0, 0.0, 0.0)  # red
print(color.hue)  # 0.0

color = Color(0.0, 1.0, 0.0)  # green
print(color.hue)  # ~0.33

color = Color(0.0, 0.0, 1.0)  # blue
print(color.hue)  # ~0.67
```

```python_repl
>>> 0.0
>>> 0.33
>>> 0.67
```

This is the type of color — red, green, blue, etc.
It’s a number between 0 and 1 representing the position on the color wheel:

* 0 → red
* 1/6 → yellow
* 1/3 → green
* 0.5 → cyan
* 2/3 → blue
* 5/6 → magenta
* 1 → red again

#### • `color.saturation_value`

```python
from pratik.color import Color

color = Color(1.0, 1.0, 1.0)  # white
print(color.saturation_value)  # no color

color = Color(1.0, 0.0, 0.0)  # red
print(color.saturation_value)  # full color
```

```python_repl
>>> 0.0
>>> 1.0
```

Saturation (color strength) in the HSV model.

* 0 = dull (grayish), 1 = intense
* Formula: (max - min) / max, unless max = 0

#### • `color.saturation_lightness`

```python
from pratik.color import Color

color = Color(0.5, 0.5, 0.5)
print(color.saturation_lightness)  # pure gray

color = Color(0.9, 0.2, 0.2)
print(color.saturation_lightness)  # quite saturated
```

```python_repl
>>> 0.0
>>> 0.78
```

Saturation in the HSL model, which behaves a bit differently:

* Strongest around lightness = 0.5
* Formula: (max - min) / (1 - |2L - 1|) when not gray

#### • `color.hsl`

```python
from pratik.color import Color

color = Color(0.9, 0.1, 0.1)  # strong red
print(color.hsl)

color = Color(0.5, 0.5, 0.5)  # gray
print(color.hsl)
```

```python_repl
>>> (0.0, 0.8, 0.5)
>>> (0, 0, 0.5)
```

This returns a tuple: (hue, saturation, lightness) from the HSL model.