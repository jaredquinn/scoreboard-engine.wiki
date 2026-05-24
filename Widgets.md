# Timer

A timer that counts up and down in seconds and additionally tracks any paused (stoppage time).

* The master `is_running` value controls if the timer responds to ticks at all. 
* The `is_paused` state controls if the ticks update the clock or the stoppage (pause) timer.

## Configuration

```xml
   
    <widget>
        <id>match_clock</id>
        <type>Timer</type>

        <initial_seconds>0</initial_seconds>
        <is_down>false</is_down>
        <min_value>0</min_value>
        <max_value>1200</max_value>
        <reset_on_start>false</reset_on_start>
        <format>mm:ss</format>
    </widget>
```

### Configuration values

- `initial_seconds` (integer) - Value to set the timer to when initializing/resetting.
- `is_down` (bool) - True for countdown and false for countup timers
- `min_value` (integer) - Lowest value allowed for timer (in seconds)
- `max_value` (integer) - Largest value allowed for timer (in seconds)
- `format` (string) - Format string to use for formatted times (default: mm:ss)
- `reset_on_start` (bool) - Automatically reset the clock when starting


## API Actions

|Action|Value Type|Description|
|---|---|---|
|set|integer|Set current time in seconds|
|set|string|Set current time from formatted string|
|set_min|integer|Set minimum value for timer in seconds|
|set_max|integer|Set maximum value for timer in seconds|
|set_direction|string|UP or DOWN as a string to set direction|
|set_initial|integer|Set initial value (used on reset) for timer in seconds|
|start||Start timer and optionally perform reset if reset_on_start set|
|stop||Stop Timer responding to ticks|
|toggle||Toggle timer start/top state|
|pause||Toggle Pause state of timer|
|reset||Perform reset of timer and set to unpaused, stopped, also clears stoppage time|

## Flat Data Structure

The primary value of the field contains the current clock in seconds only.

Additional values provided in the flat data structure are:

- `_formatted_time` - Current value formatted with the format string
- `_paused_formatted` - Current value of the stoppage clock formatted with the format string.
- `_paused_time` - Current value of the stoppage clock in seconds
- `_paused` - Boolean, true if clock is paused
- `_running` - Boolean, true if clock is running

