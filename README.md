# ☁️ Lightweight Weather Dashboard

A clean and responsive web application to quickly retrieve and display current weather data for any city using the OpenWeatherMap API.

## ✨ Features

*   **Real-time Weather Data:** Displays current temperature, humidity, and weather conditions.
*   **City Search:** Easily search for weather information by city name.
*   **Responsive Design:** Optimized for a seamless experience across various devices (desktops, tablets, and mobile phones).
*   **Intuitive UI:** A clean and modern user interface powered by Tailwind CSS.
*   **Dynamic Icons:** Shows a relevant weather icon based on current conditions.

## 🚀 Technologies Used

*   **HTML5:** For the core structure of the web page.
*   **Tailwind CSS:** For rapid and responsive styling.
*   **JavaScript (ES6+):** For fetching data from the API and dynamic content updates.
*   **OpenWeatherMap API:** To access global weather data.

## 🛠️ Setup and Installation

To get this weather dashboard up and running, follow these simple steps:

1.  **Clone the Repository (or copy `index.html`):**
    If this were a repo, you'd clone it. For a single file, just save the `index.html` content to a file named `index.html` on your local machine.

2.  **Get an OpenWeatherMap API Key:**
    *   Go to the [OpenWeatherMap website](https://openweathermap.org/api).
    *   Sign up for a free account.
    *   Once logged in, navigate to your API keys section and generate a new key. Keep this key handy.

3.  **Update `index.html`:**
    *   Open the `index.html` file in a text editor.
    *   Locate the JavaScript section (towards the end of the `<body>` tag).
    *   Find the line `const API_KEY = 'YOUR_OPENWEATHERMAP_API_KEY';`
    *   Replace `'YOUR_OPENWEATHERMAP_API_KEY'` with the actual API key you obtained from OpenWeatherMap.

    ```javascript
    const API_KEY = 'YOUR_OPENWEATHERMAP_API_KEY'; // <--- Replace this!
    ```

4.  **Open in Browser:**
    *   Simply open the `index.html` file in your preferred web browser (e.g., Chrome, Firefox, Safari).

## 🖥️ Usage

1.  Once the page loads, you will see an input field labeled "Enter city name."
2.  Type the name of any city (e.g., "London", "New York", "Tokyo") into the input field.
3.  Click the "Search" button or press `Enter` on your keyboard.
4.  The dashboard will display the current temperature, weather condition, and humidity for the specified city, along with a corresponding weather icon.

## 🤝 Contributing

Contributions are welcome! If you have suggestions for improvements or new features, feel free to:

1.  Fork the repository.
2.  Create a new branch (`git checkout -b feature/AmazingFeature`).
3.  Make your changes.
4.  Commit your changes (`git commit -m 'Add some AmazingFeature'`).
5.  Push to the branch (`git push origin feature/AmazingFeature`).
6.  Open a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](#license) file for details.
