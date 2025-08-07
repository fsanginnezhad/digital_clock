# Digital Clock Application

A simple yet elegant digital clock built with Python's Tkinter library that displays the current time in HH:MM:SS format.

## Features

- **Real-time Display**: Shows current time updating every second
- **Customizable Appearance**: 
  - Adjustable font style and size
  - Customizable background and foreground colors
  - Configurable border width
- **Fixed Window Size**: Non-resizable window for consistent display
- **Lightweight**: Minimal resource usage

## Installation

No additional installation required beyond Python's standard libraries:

```python
from tkinter import Label, Tk
import time
```

## Usage

1. Run the script to launch the digital clock
2. The window will display the current time in HH:MM:SS format
3. The clock updates automatically every second

## Customization Options

You can easily modify the appearance by changing these variables:

```python
# Window settings
app_window.geometry("420x150")  # Width x Height
app_window.resizable(0, 0)      # Disable window resizing

# Display settings
text_font = ("Boulder", 68, 'bold')  # (Font, Size, Style)
background = "#f2e750"               # Background color
foreground = "#363529"               # Text color
border_width = 25                    # Border thickness
```

## Technical Details

- Uses `time.strftime()` to get current time
- Updates display every 200ms (configurable via `label.after()`)
- Tkinter's grid system for layout management

## How It Works

1. Creates a Tkinter window with fixed dimensions
2. Configures a label widget with specified font and colors
3. The `digital_clock()` function:
   - Gets current time using `time.strftime()`
   - Updates the label text
   - Schedules itself to run again after 200ms
4. Main event loop keeps the application running

## Extending Functionality

Potential enhancements could include:
- Date display
- Multiple timezone support
- Themes or color schemes
- Alarm functionality

## Requirements

- Python 3.x
- Tkinter (usually included with Python installations)

## License

Free to use and modify - no restrictions
