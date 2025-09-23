# 1brc-innedag (60 min) 🔑

## Challenge

Turn this:
```csv
Oslo;1.1
Livingstone;20.2
Valletta;6.0
Nouakchott;9.1
Oulu;-3.4
Dakar;16.0
Reggane;50.7
Kandi;36.3
Gaborone;31.0
Detroit;10.8
... (999 999 990 more lines truncated)
```

into something like:

```json
{
  "Oslo": { "min": -17.5, "avg": 15.2, "max": 37.5 },
  "London": { "min": -7.5, "avg": 18.2, "max": 41.1 },
  ...
}
```
*and* do this as fast as possible. 🛫


## Do this before attending 🚦
Download your preferred language:

- [1 Billion Row Challenge](https://1brc.dev/)
    - c/c++ 󰙲
    - python 󰌠
    - go 󰟓
    - JavaScript 󰌞
    - Rust 󱘗
    - Zig 
    - PHP 󰌟
    - C# 󰌛
- [1 Billion Row Challenge - Java ](https://github.com/gunnarmorling/1brc)
- [1 Billion Row Challenge - Kotlin 󱈙](https://github.com/michael-johansen/1brc-kotlin)
    - By myself

Check that your project compiles and setup in your preferred editor.

Create the measurements. Will usually take about 1 to 5 minutes and create a sizable file:
```
-rw-r--r-- 1 zvpunry zvpunry  13G Sep 22 15:38 measurements.txt
```

## Intro (5 min) 👋

### [Rules and limits](https://1brc.dev/#rules-and-limits)

No external library dependencies may be used. That means no lodash, no numpy, no Boost, no nothing. You're limited to the standard library of your language.

Implementations must be provided as a single source file. Try to keep it relatively short; don't copy-paste a library into your solution as a cheat.

The computation must happen at application runtime; you cannot process the measurements file at build time

Input value ranges are as follows:
    Station name: non null UTF-8 string of min length 1 character and max length 100 bytes (i.e. this could be 100 one-byte characters, or 50 two-byte characters, etc.)
    Temperature value: non null double between -99.9 (inclusive) and 99.9 (inclusive), always with one fractional digit

There is a maximum of 10,000 unique station names.

Implementations must not rely on specifics of a given data set. Any valid station name as per the constraints above and any data distribution (number of measurements per station) must be supported.

#### Rules and limit addendum
Do whatever you like for this workshop. But I would ignore these:
- single source file limitation
- use whatever library makes sense for your language.

### Tips
1. Start with a naive/idiomatic solution for your chosen language 🐌
    - This will *probably* be very slow (1.5 min on my laptop, best java solution ~1 sec)
2. Identify the most important problem (singular), fix it, repeat until happy 🔍 
    - You *could* start optimizing many issues right now, but you want to identify where you can get the biggest gain. *No premature optimization*
    - Use a profiling tool(s), if available, to determine where the application spends it time. 
3. Parallelize the tasks to better utilize _all available_ hardware: 🚌
    - CPU usage (identify number of (virtual) cores and adapt number of worker threads)
    - Disk access (try to approach the disk read capacity)
4. Memory should probably not be a big issue for a ~13 GB file, but having multiple copies in memory at once might be problematic.
    - The OS nowadays are very good a handling *memory mapped files*
    - Do you actually need to keep everything in memory?


## Workshop (45 min) 👷

Individual work or groups: Whatever you prefer. 

I'll be available for questions, unless something very language specific comes up, then *you* are the expert 🤓

## Summary (10 min) 🔬

Share your experience. Examples:
- did you learn anything?
- how did your solution compare to your languages idiomatic solution?
- why is this (software) engineering?


