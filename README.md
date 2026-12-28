# Weather-station
A Raspberry Pi 5 weather station integrating five sensors to monitor environmental conditions. This project taught me patience, precision, and perseverance, while showing me that every component has its purpose and that understanding how individual parts work together is fundamental to engineering.
[weather station code.txt](https://github.com/user-attachments/files/36905175/weather.station.code.txt)
"""Raspberry Pi 5 weather station.

Reconstruction from the December 2026 project notes, not the original
verbatim source. Verify ADC channel assignments against your wiring.
"""
<img width="3024" height="4032" alt="IMG_4028" src="https://github.com/user-attachments/assets/e77f9a44-6de9-44a1-9703-80b542f4243b" />
<img width="3024" height="4032" alt="IMG_4025" src="https://github.com/user-attachments/assets/71b2b4f5-e709-4fae-ba69-8fd8dc7911d4" />
<img width="3024" height="4032" alt="IMG_4026" src="https://github.com/user-attachments/assets/5321da21-5c49-46e0-91c6-bc37b383bab8" />

import time
from datetime import datetime

import board
import smbus
import adafruit_dht
import Adafruit_BMP.BMP085 as BMP

ADC_ADDRESS = 0x48
LIGHT_CHANNEL = 1
RAIN_CHANNEL = 2
INTERVAL_SECONDS = 5


class WeatherStation:
    def __init__(self):
        self.bus = smbus.SMBus(1)
        self.bmp = BMP.BMP085(busnum=1)
        self.dht = adafruit_dht.DHT11(board.D4, use_pulseio=False)

    def read_adc(self, channel):
        self.bus.write_byte(ADC_ADDRESS, 0x40 | channel)
        self.bus.read_byte(ADC_ADDRESS)  # Discard previous conversion.
        return self.bus.read_byte(ADC_ADDRESS)

    def read(self):
        try:
            temperature = self.dht.temperature
            humidity = self.dht.humidity
        except RuntimeError:
            temperature = None
            humidity = None

        return {
            "temperature": temperature,
            "humidity": humidity,
            "pressure": round(self.bmp.read_pressure() / 100, 2),
            "light": self.read_adc(LIGHT_CHANNEL),
            "rain": self.read_adc(RAIN_CHANNEL),
        }

    def close(self):
        self.dht.exit()
        self.bus.close()


def main():
    station = WeatherStation()
    try:
        while True:
            print(datetime.now().isoformat(timespec="seconds"))
            readings = station.read()
            for key, value in readings.items():
                print(f"{key}: {value}")
            print("-" * 30)
            time.sleep(INTERVAL_SECONDS)
    except KeyboardInterrupt:
        pass
    finally:
        station.close()


if __name__ == "__main__":
    main()
