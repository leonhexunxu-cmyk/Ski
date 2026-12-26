# Ski Time 2027 — Release notes

**Snapshot date:** 26 December 2026  
**Repository:** [leonhexunxu-cmyk/Ski](https://github.com/leonhexunxu-cmyk/Ski)  
**Commit:** [a8d7684](https://github.com/leonhexunxu-cmyk/Ski/commit/a8d7684a4a2e6495b23fd031a60cb6389b849ef2)

## Highlights

This snapshot adds a live time-conversion panel and improves the ski countdown's progress tracking and accessibility.

## What's new

- **Live time converter:** displays the time remaining until the ski trip as total months, weeks, days, hours, minutes, and seconds.
- **Adjustable precision:** choose between 0 and 8 decimal places; the default is 2.
- **Cumulative progress:** calculates progress from 13 September 2026 to 6 February 2027, clamped to the 0–100% range.
- **Live updates:** the countdown, progress indicator, and converted values refresh continuously.
- **Improved accessibility:** clearer labels for the countdown and progress bar, including an accessible progress value.
- **Reduced-motion support:** respects the operating system's reduced-motion preference.
- **Responsive layout:** the converter adapts to smaller screens.

## Existing experience retained

- Countdown to **6 February 2027**.
- Months, weeks, days, hours, minutes, seconds, and milliseconds display.
- Light/dark theme toggle.
- Animated intro, falling snow, and mountain backdrop.

## Technical notes

- The countdown target and progress dates are constructed in the browser's local time zone.
- Converter months use the average Gregorian month length (365.2425 days divided by 12); the main countdown uses calendar-month boundaries.
- This is a static HTML/CSS/JavaScript page; no backend or build step is required.

## Verification

The updated `index.html` was committed to the `main` branch. These notes describe the committed source snapshot; they do not assert that a GitHub Pages deployment completed successfully.
