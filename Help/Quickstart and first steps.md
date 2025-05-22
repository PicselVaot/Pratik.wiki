# Prerequisites

We'll assume the library has already been installed during this tutorial.  
If not, you can refer to the tutorial
([➔ How to install](https://github.com/LassaInora/Pratik/wiki/How-to-install-the-library))

# First steps

## Exemple

```python
import time
import pratik

pratik.clear()
print("*It was a long time ago somewhere in the files of the", pratik.get_root(), "folder*")
print("Young child: Venerable ancestor, how old are you?")
age = pratik.enter("You: Venerable ancestor... Venerable ancestor... Oh, come on! I only have ")
print("Young child:", pratik.humanize_number(age ** 2) if age ** 2 > 999 else age ** 2, "years! That's huge!")
print("You: You cheeky little one!! Feel the time I've spent and adore me!")
divide = pratik.gcd(age, 2 * 3 * 4 * 5 * 6 * 7 * 8 * 9)
for x in range(age // divide):
    pratik.progress_bar(x, (age * 31536000) + (age // divide), width=40)
    time.sleep(1)
print(
    "\rYou: Okay. That bothers me. Leave and I won't see you again! "
    "For", divide, "year" + ('s' if divide > 1 else '') + "!!"
)
```

## Key Functions Overview

* [`pratik.clear`](https://github.com/LassaInora/Pratik/wiki/functions#function-clear)  
Clears the console, useful for cleaning up the display between different steps in your program.

* [`pratik.get_root`](https://github.com/LassaInora/Pratik/wiki/functions#function-get_root)  
Returns the path to the project's root directory, making it easier to access relative files.

* [`pratik.enter`](https://github.com/LassaInora/Pratik/wiki/functions#function-enter)  
Improved user input function, allowing you to specify the expected return type. By default, it returns an integer.

* [`pratik.humanize_number`](https://github.com/LassaInora/Pratik/wiki/functions#function-humanize_number)  
Formats a number into a readable string, adding separators for thousands.

* [`pratik.gcd`](https://github.com/LassaInora/Pratik/wiki/functions#function-gcd)  
Calculates the greatest common divisor (GCD) of two integers.

* [`pratik.progress_bar`](https://github.com/LassaInora/Pratik/wiki/functions#function-progress_bar)  
Displays a progress bar in the console, useful for viewing the progress of long-running tasks.

## Compatibility

Pratik is compatible with Python 3.7 and later.

---

For more information and advanced features, check out the full
[documentation on Pratik's GitHub](https://github.com/LassaInora/Pratik/wiki/).