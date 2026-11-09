# SkyCast Pro

A weather dashboard built with plain HTML, CSS and JavaScript. Search for a city to see its current
weather and a 5-day forecast, using data from the [OpenWeatherMap API](https://openweathermap.org/api).

<img width="2827" height="1470" alt="SkyCast Pro showing current weather and a 5-day forecast" src="https://github.com/user-attachments/assets/e91193a3-4926-4814-80df-e78a045374a7" />

## Features

- **Current weather:** temperature, "feels like", conditions, humidity, wind speed and pressure.
- **5-day forecast:** one reading per day, taken from the API's 3-hourly forecast.
- **Today's date** shown automatically.
- **Responsive layout** with a frosted-glass ("glassmorphism") design.

## How it works

`script.js` requests the current weather and the forecast in parallel with `fetch` and
`Promise.all`, then updates the page. The forecast endpoint returns a reading every 3 hours, so the
app takes every 8th reading to get one per day.

## Run it

```bash
git clone https://github.com/georgepol1023/Weather-App.git
cd Weather-App
```

Then open `index.html` in your browser. To use your own API key, sign up for a free key at
[openweathermap.org](https://openweathermap.org/api) and replace the `apiKey` value at the top of
`script.js`.

## Built with

HTML5, CSS3 (Flexbox, Grid) and JavaScript (ES6, Fetch API, async/await).
