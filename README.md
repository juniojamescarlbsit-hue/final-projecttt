# final-projecttt




<?php
$name = "";
$age = "";
$course = "";
$hobby = "";
$about = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = $_POST["name"] ?? "";
    $age = $_POST["age"] ?? "";
    $course = $_POST["course"] ?? "";
    $hobby = $_POST["hobby"] ?? "";
    $about = $_POST["about"] ?? "";
}

function safe($value) {
    return htmlspecialchars((string)$value, ENT_QUOTES, 'UTF-8');
}
?>

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Group 3 Team Profile</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f2f2;
            margin: 0;
            padding: 20px;
            text-align: center;
        }

        h1 {
            color: #333;
        }

        .team {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
        }

        .member {
            background-color: white;
            width: 250px;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 3px 8px rgba(0,0,0,0.1);
            overflow-wrap: anywhere;
        }

        .member img {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            object-fit: cover;
        }

        .member h2 {
            margin-bottom: 5px;
        }

        .member p {
            color: #555;
        }

        .form {
            background-color: white;
            width: 300px;
            margin: 30px auto;
            padding: 20px;
            border-radius: 10px;
        }

        .form input,
        .form textarea {
            width: 90%;
            padding: 8px;
            margin: 5px;
            box-sizing: border-box;
        }

        button {
            padding: 10px 20px;
            background-color: #333;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            opacity: 0.85;
        }

        .api-section {
            margin-top: 40px;
        }

        .weather-box {
            background: white;
            max-width: 400px;
            margin: 20px auto;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 3px 8px rgba(0,0,0,0.1);
        }

        .weather-box input {
            padding: 10px;
            width: 65%;
            border: 1px solid #ccc;
            border-radius: 5px;
        }

        .weather-box button {
            background-color: #007bff;
        }

        #temperature {
            font-size: 45px;
            font-weight: bold;
            color: #007bff;
            margin: 10px;
        }

        #weatherStatus {
            color: #555;
        }

        .weather-info {
            color: #444;
            line-height: 1.8;
        }
    </style>
</head>

<body>

    <h1>Group 3</h1>
    <p>Get to know our team members.</p>

   

    <div class="team">

        <div class="member">
            <img src="james.jpeg.jpg" alt="James">
            <h2>James Carl Junio</h2>
            <h3>Student</h3>
            <p>Age: 24</p>
            <p>Course and section: BSIT3K</p>
            <p>Hobby: Playing Online games</p>
            <p>About Me: I'm the Guild Master of the Honor of Kings division of PLMUN Celestial Esports.</p>
        </div>

        <div class="member">
            <img src="peter parker.jpg" alt="Peter">
            <h2>Peter Parker</h2>
            <h3>Student</h3>
            <p>Age: 20</p>
            <p>Course and section: BSIT3K</p>
            <p>Hobby: Photography</p>
            <p>About Me: I have superpowers.</p>
        </div>

       

        <?php if ($_SERVER["REQUEST_METHOD"] == "POST"): ?>

        <div class="member">
            <h2><?php echo safe($name); ?></h2>
            <h3>Student</h3>
            <p>Age: <?php echo safe($age); ?></p>
            <p>Course and section: <?php echo safe($course); ?></p>
            <p>Hobby: <?php echo safe($hobby); ?></p>
            <p>About Me: <?php echo safe($about); ?></p>
        </div>

        <?php endif; ?>

    </div>

    

    <div class="form">

        <h2>Add New Member</h2>

        <form method="POST">

            <input type="text" name="name"
                placeholder="Name" required>

            <input type="number" name="age"
                placeholder="Age" required>

            <input type="text" name="course"
                placeholder="Course and Section" required>

            <input type="text" name="hobby"
                placeholder="Hobby" required>

            <textarea name="about"
                placeholder="About Me" required></textarea>

            <br><br>

            <button type="submit">Add Member</button>

        </form>

    </div>

   

    <div class="api-section">

        <h1>Weather Information</h1>
        <p>Check the current weather in your city.</p>

        <div class="weather-box">

            <h2>🌤 Weather Forecast</h2>

            <input
                type="text"
                id="city"
                placeholder="Enter city name"
                value="Las Piñas"
            >

            <button onclick="getWeather()">Search</button>

            <p id="weatherStatus">
                Enter a city and click Search.
            </p>

            <h1 id="temperature">--°C</h1>

            <h3 id="weatherDescription">
                Weather condition
            </h3>

            <div class="weather-info">

                <p id="location">📍 Location: --</p>

                <p id="humidity">💧 Humidity: --</p>

                <p id="wind">💨 Wind Speed: --</p>

                <p id="feelsLike">🌡 Feels Like: --</p>

                <p id="updated">🕒 Updated: --</p>

            </div>

        </div>

    </div>

    

    <script>

        async function getWeather() {

            const city = document.getElementById("city").value.trim();

            const status = document.getElementById("weatherStatus");

            if (!city) {
                status.textContent = "Please enter a city name.";
                return;
            }

            status.textContent = "Loading weather information...";

            document.getElementById("temperature").textContent = "--°C";

            try {

               

                const geoURL =
                    "https://geocoding-api.open-meteo.com/v1/search?name=" +
                    encodeURIComponent(city) +
                    "&count=1&language=en&format=json";

                const geoResponse = await fetch(geoURL);

                if (!geoResponse.ok) {
                    throw new Error("Unable to search city.");
                }

                const geoData = await geoResponse.json();

                if (!geoData.results || geoData.results.length === 0) {
                    throw new Error("City not found. Try another city.");
                }

                const place = geoData.results[0];

                const latitude = place.latitude;
                const longitude = place.longitude;

               

                const weatherURL =
                    "https://api.open-meteo.com/v1/forecast?latitude=" +
                    latitude +
                    "&longitude=" +
                    longitude +
                    "&current=temperature_2m,relative_humidity_2m,apparent_temperature,weather_code,wind_speed_10m&timezone=auto";

                const weatherResponse = await fetch(weatherURL);

                if (!weatherResponse.ok) {
                    throw new Error("Unable to get weather data.");
                }

                const weatherData = await weatherResponse.json();

                const current = weatherData.current;

                

                const weatherCodes = {
                    0: "Clear Sky ☀️",
                    1: "Mainly Clear 🌤",
                    2: "Partly Cloudy ⛅",
                    3: "Overcast ☁️",
                    45: "Foggy 🌫",
                    48: "Rime Fog 🌫",
                    51: "Light Drizzle 🌦",
                    53: "Moderate Drizzle 🌦",
                    55: "Heavy Drizzle 🌧",
                    61: "Light Rain 🌧",
                    63: "Moderate Rain 🌧",
                    65: "Heavy Rain 🌧",
                    71: "Light Snow ❄️",
                    73: "Moderate Snow ❄️",
                    75: "Heavy Snow ❄️",
                    80: "Rain Showers 🌦",
                    81: "Moderate Rain Showers 🌧",
                    82: "Heavy Rain Showers 🌧",
                    95: "Thunderstorm ⛈",
                    96: "Thunderstorm with Hail ⛈",
                    99: "Heavy Thunderstorm ⛈"
                };

                const description =
                    weatherCodes[current.weather_code] ||
                    "Unknown Weather Condition";

                

                document.getElementById("temperature").textContent =
                    current.temperature_2m + "°C";

                document.getElementById("weatherDescription").textContent =
                    description;

                document.getElementById("location").textContent =
                    "📍 Location: " + place.name + ", " +
                    (place.admin1 ? place.admin1 + ", " : "") +
                    place.country;

                document.getElementById("humidity").textContent =
                    "💧 Humidity: " +
                    current.relative_humidity_2m + "%";

                document.getElementById("wind").textContent =
                    "💨 Wind Speed: " +
                    current.wind_speed_10m + " km/h";

                document.getElementById("feelsLike").textContent =
                    "🌡 Feels Like: " +
                    current.apparent_temperature + "°C";

                document.getElementById("updated").textContent =
                    "🕒 Updated: " + current.time;

                status.textContent =
                    "Weather information loaded successfully!";

            } catch (error) {

                status.textContent = error.message;

            }

        }

        

        getWeather();

    </script>

</body>
</html>
