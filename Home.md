Welcome to the Jasmine_Swift_1 wiki!
# Celsius to Fahrenheit Temperature Conversion with Visual Indicators

### Overview

This Swift script provides a simple solution for converting temperatures from Celsius to Fahrenheit while categorizing the Fahrenheit temperature into descriptive levels: “Cold,” “Cool,” “Warm,” and “Hot.” Each description is accompanied by an emoji to offer a visually engaging representation of the temperature range.

### Code Walkthrough

import UIKit

let celsiusTemperature = 100 // Input Celsius temperature
var fahrenheitTemperature = (celsiusTemperature * 9/5) + 32 // Conversion calculation

var fahrenheitTemperatureDescription: String // Description variable based on the converted temperature

if fahrenheitTemperature <= 5 {
    fahrenheitTemperatureDescription = "❄️ Cold" 
} else if fahrenheitTemperature >= 5 && fahrenheitTemperature <= 12 { 
    fahrenheitTemperatureDescription = "🌬️ Cool" 
} else if fahrenheitTemperature >= 13 && fahrenheitTemperature <= 24 { 
    fahrenheitTemperatureDescription = "🌤️ Warm" 
} else {
    fahrenheitTemperatureDescription = "☀️ Hot" 
}

print("🌡️ It's a \(fahrenheitTemperatureDescription) \(fahrenheitTemperature) degrees Fahrenheit.")

### Features

	1.	Celsius to Fahrenheit Conversion
Utilizes the formula:
￼
	2.	Descriptive Temperature Ranges
Categorizes the Fahrenheit temperature into one of four descriptions:
	•	Cold (<= 5°F): Displayed as ❄️ Cold.
	•	Cool (5°F < temp <= 12°F): Displayed as 🌬️ Cool.
	•	Warm (13°F <= temp <= 24°F): Displayed as 🌤️ Warm.
	•	Hot (> 24°F): Displayed as ☀️ Hot.
	3.	Emoji Integration
Provides a visual representation of temperature categories using emojis.
	4.	Dynamic Output
Combines the Fahrenheit temperature value with its corresponding description and prints it in a user-friendly format.

Example Output

For an input of 100°C, the output will be:

🌡️ It's a ☀️ Hot 212 degrees Fahrenheit.

Customization

	1.	Temperature Ranges
Modify the thresholds in the if-else statements to customize temperature categories.
	2.	Descriptions and Emojis
Update the fahrenheitTemperatureDescription variable to include different emojis or text.

Use Case

This script is ideal for:
	•	Educational purposes to demonstrate temperature conversion and conditional logic in Swift.
	•	Projects requiring visually enhanced data representation.

Additional Notes

	•	The script assumes input as a valid Celsius temperature (Int type).
	•	Consider enhancing the script to accept dynamic user input for broader utility.