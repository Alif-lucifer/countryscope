# CountryScope

CountryScope is a website for exploring countries. The user searches for a country and sees its flag, capital, currency, population, region, languages and area. Each country card also has a button that shows the live weather in its capital city.

**Live site:** [countryscopealif.netlify.app](https://countryscopealif.netlify.app/)

## Features

- Search for any country by name, by clicking **Search** or pressing Enter
- Shows up to 10 matching countries, for example "united" finds several
- Each country card shows its flag, common name, official name, capital, currency with its symbol, population, region, languages and area in km²
- A **More Details (Weather)** button on each card shows the live weather in the capital
- The weather part shows the temperature, a weather icon, what it feels like, humidity, wind speed, today's highest and lowest temperature, sunrise and sunset
- Clicking the button again hides the weather
- Clear messages when the search box is empty, no country is found or the API sends an error
- Works for countries with no capital or with a capital name that has an apostrophe, like N'Djamena

## How it works

1. The user types a country name and clicks **Search**.
2. `fetch()` sends the name to the REST Countries API, with the API key in the request header.
3. A `for` loop goes through the results and creates one card for each country with `createElement` and `innerHTML`.
4. When the user clicks **More Details (Weather)**, the capital's latitude and longitude are sent to the Open-Meteo API.
5. Open-Meteo sends back a weather code, and the `weatherType()` function turns it into text and an icon, such as "Rain" with a rain cloud.

## APIs used

| API | What it gives | Key needed |
|---|---|---|
| [REST Countries](https://restcountries.com/) (v5) | Country details and flags | Yes, free |
| [Open-Meteo](https://open-meteo.com/) | Live weather and today's forecast | No |

## Tools used

- HTML
- CSS
- JavaScript
- REST Countries API
- Open-Meteo API

## Files

```
CountryScope/
├── index.html    navbar, search area, results, about and footer
├── style.css     layout, colors and card design
└── script.js     country search, country cards and weather
```

## How to run

1. Download or clone this repository.
2. Get a free API key from [restcountries.com/sign-up](https://restcountries.com/sign-up).
3. Open `script.js` and put your key in this line:
   ```js
   var apiKey = "PUT_YOUR_KEY_HERE";
   ```
4. Open the folder with the Live Server extension in VS Code, or visit the live site.

Opening `index.html` by double-clicking may not work, because the API request needs the page to run from a server.

## Note

This project was made for learning purposes. Country data comes from REST Countries and weather data comes from Open-Meteo.
