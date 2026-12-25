# 📏 Unit conversions

🌐 **Use it online:** https://gabrielgrc.github.io/unit-conversions/

A web app that converts between United States customary units and metric units, in both directions. Type in either number, or drag the sliding double scale, and the other side follows.

It is plain HTML, CSS and JavaScript, with nothing to install or build.

## ✨ Features

- 🔄 Conversion in both directions: type on the US side or the metric side
- 🎚️ A draggable double scale, inspired by the slide rule
- 🧍 Heights as feet and inches together, such as 6 ft 6 in
- 📋 Your value shown in every other unit of the same kind
- 🏃 Familiar values for reference, such as the freezing point of water or a marathon
- 🧮 The formula for the selected units, in both directions
- 🎯 Rounding control and copy buttons
- 🌗 Light and dark mode, following the device's setting
- 📱 Layout for phones, tablets and computers
- 💾 Last values remembered in the browser

## 📐 Units

| Kind | US customary | Metric |
| --- | --- | --- |
| 🌡️ Temperature | Fahrenheit | Celsius, kelvin |
| ⚖️ Weight | ounces, pounds, short tons, grains | kilograms, grams, milligrams, tonnes |
| 📏 Length | inches, feet, feet and inches, yards, miles | meters, centimeters, millimeters, kilometers |
| 🗺️ Area | square inches, square feet, square yards, acres, square miles | square meters, square centimeters, hectares, square kilometers |
| 🥛 Volume | teaspoons, tablespoons, fluid ounces, cups, pints, quarts, gallons, cubic inches, cubic feet, cubic yards | liters, milliliters, cubic centimeters, cubic meters |
| 🚗 Speed | miles per hour, feet per second | kilometers per hour, meters per second |
| 🎈 Pressure | psi, inches of mercury, pounds per square foot | kilopascals, bars, hectopascals, pascals, megapascals |
| 💪 Force | ounce-force, pound-force, kips | newtons, kilonewtons, kilogram-force |
| 🔥 Energy | BTU, foot-pounds, therms | kilojoules, joules, megajoules, kilowatt-hours, kilocalories |
| ⚡ Power | horsepower, BTU per hour, foot-pounds per second | kilowatts, watts, megawatts, metric horsepower (cv) |
| ⛽ Fuel economy | miles per gallon | liters per 100 km, kilometers per liter |

Volumes use US liquid measures, which differ from British ones.

## 🚀 Run it on your computer

Download the project and open `index.html` in a browser. An internet connection is only needed to load the Saira typeface from Google Fonts. Without it, the app works the same with a system font.

## 📁 Project structure

```
index.html                  Page and conversion code
css/
  style.css                 All styling
images/
  favicon.svg               Main browser tab icon
  favicon-32.png            Icon for browsers without SVG icon support
  apple-touch-icon.png      iPhone and iPad Home Screen icon
README.md
```

## 🛠️ Add a unit

Units are listed in the `Q` array at the start of the script in `index.html`. Each one has a symbol, a name and its size in the base unit of its kind. For example, this is the yard, in meters:

```js
['yd','yards',.9144]
```

Add a line like this to the `us` or `me` list of the right kind. The menu, the unit list, the scale and the formula pick it up automatically.
