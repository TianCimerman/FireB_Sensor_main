🔥 FireB_Sensor_main

This project is built for the FireBeetle ESP32-E board using PlatformIO.
It reads temperature and humidity data from an Adafruit SHT4x sensor, measures battery voltage, and sends the data via UDP over Wi-Fi to a server (e.g., Telegraf + InfluxDB).

✨ Features

Connects ESP32-E to Wi-Fi.

Reads sensor data (temperature, humidity) using Adafruit SHT4x.

Monitors battery voltage via analog input.

Sends collected data to a configured server using UDP.

Uses deep sleep mode to save power (wakes up periodically).

⚡ Technologies

ESP32 (FireBeetle board)

PlatformIO / Arduino framework

Adafruit SHT4x sensor library

Wi-Fi & UDP communication
