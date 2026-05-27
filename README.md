# WordWeather 🌤️⛈️

**Transform your text into atmospheric vibes! WordWeather analyzes your writing's sentiment and complexity to generate a personalized weather forecast for your words.**

## Overview

WordWeather is a fun, lightweight single-page web application that converts text into a "weather forecast." By parsing the input text for sentiment (using keywords) and complexity (using sentence length), it dynamically updates the UI to reflect the "vibe" of the text. Whether you're pasting in an academic essay, toxic group chat tea, or chill poetry, WordWeather will tell you if it's a sunny day, a freezing blizzard, or a full-on thunderstorm.

## Main Functionality

The core functionality revolves around two main text analysis metrics:

*   **Cloud Density (Complexity):** Calculated based on the average length of sentences. Longer, more complex sentences (like those in academic essays) generate higher cloud density, turning clear skies into overcast or thunderstorm conditions.
*   **Temperature (Sentiment):** Starts at a cozy 22°C baseline. The app scans the text for specific "hype" words (which increase the temperature) and "toxic" words (which decrease the temperature).

Based on these two metrics, WordWeather determines the overall **Condition Vibe**:
*   **Clear Skies ☀️:** The default chill vibe.
*   **Overcast ☁️:** Triggered by moderate text complexity.
*   **Thunderstorm ⛈️🚨:** Triggered by high text complexity (includes a visual rain effect).
*   **Absolute Heatwave 🔥🌴:** Triggered by highly positive/hype text.
*   **Freezing Blizzard 🥶❄️:** Triggered by negative/toxic text.

## Architecture

WordWeather is built entirely as a standalone, client-side application contained within a single file (`word whether.html`).

### Technologies Used

*   **HTML5:** Provides the semantic structure of the app, including the input textarea, the check forecast button, and the dashboard for displaying the weather metrics.
*   **CSS3:** Handles the visual styling, responsive design, and dynamic background colors. It also utilizes CSS animations to create the falling rain effect for thunderstorm conditions. Variables are used for consistent theming.
*   **Vanilla JavaScript:** Powers the core logic of the application:
    *   **Text Processing:** Splits text into words and sentences using Regular Expressions to calculate the average sentence length.
    *   **Sentiment Analysis:** Uses predefined dictionaries (`hypeWords` and `toxicWords`) to adjust the temperature score based on keyword matches.
    *   **DOM Manipulation:** Dynamically updates the background color, dashboard values (Condition, Temperature, Cloud Density), and toggles visual effects (like the `makeItRain` function) based on the calculated metrics.

## How to Run

Since WordWeather is a static HTML file with no external dependencies or backend requirements, you can run it simply by opening `word whether.html` in any modern web browser.
