# Getting started with Arduino IDE
*(Updated 29 Oct 2023)*

## 1. Download and Install USB serial driver
First, after connecting the ESP32 board to your computer, you need to install the USB driver to work with it. Just click the link below to download the driver.

[USB driver](https://raw.githubusercontent.com/wirelesscrafters/Documents/blob/main/etc/CH341SER.EXE)

Run the executable file from downloaded.

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/usb_run.png" alt="usb_run" />
</p>

Then, Click install the USB driver file.

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/usb_install.png" alt="usb_install" />
</p>

After install success you can close it.

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/usb_success.png" alt="usb_success" />
</p>

## 2. Download and Install JAVA
To run the Arduino IDE, you need to have JAVA installed on your computer. If you don't have it, please visit the following website to download and install the latest version: http://java.com/download.

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/java_webpage.png" alt="java_webpage" />
</p>

## 3. Download and Install Arduino IDE
**We recommend using the legacy version (1.8.19) with the ESP32**. Although version 2 works well with Arduino, there are still some bugs and unsupported features for the ESP32, please visit the following website to download https://www.arduino.cc/en/software.

Please scroll down until you find the section for the legacy version.

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/arduino_page.png" alt="arduino_page" />
</p>

Select your operating system and download the software. For Windows, we recommend the **'Windows ZIP file'**.
After the download is complete, unzip the file and run the executable file named **'arduino.exe'**.

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/arduino_open.png" alt="arduino_open" />
</p>

The Arduino IDE program should open.

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/arduino_program.png" alt="arduino_program" />
</p>

## 4. Add ESP32 board support in Arduino IDE

In order to program the ESP32 using the Arduino IDE, you need to add support for the ESP32 boards. Please follow the steps below.

4.1 On Arduino IDE, Go to **File > Preferences**

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/arduino_preference.png" alt="arduino_preference" />
</p>

4.2 Enter the following into the **'Additional Board Manager URLs'** field. This will add support for ESP32 boards. Then, click the **'OK'** button.

```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/arduino_add_url.png" alt="arduino_add_url" />
</p>

4.3 On Arduino IDE, Go to **Tools > Board > Boards Manager…**

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/arduino_boardmanager.png" alt="arduino_boardmanager" />
</p>

4.4 Search for **'esp32'** and install **'ESP32 by Espressif Systems'**. After the installation is complete, click the **'Close'** button, and then restart your Arduino IDE by closing the program and opening it again.

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/arduino_esp32_install.png" alt="arduino_esp32_install" />
</p>

4.5 Select ESP32 board, Go to **Tools > Board > ESP32 arduino > ESP32 Dev Module** and check that you have ESP32

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/arduino_select_board.png" alt="arduino_select_board" />
</p>

4.6 Plug device with USB Type C cable and check serial port number

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/arduino_select_port.png" alt="arduino_select_port" />
</p>

## 5. Upload example code

Select example code for check ESP32 chipset ID.

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/arduino_getchip.png" alt="arduino_get_chip" />
</p>

Next, click the upload icon following the image below to upload the code to the ESP32 board.

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/arduino_upload_code.png" alt="arduino_upload_code" />
</p>

Then wait for the program to compile the source code and complete the upload. The progress should reach 100%, and the ESP32 will reset.

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/arduino_upload_success.png" alt="arduino_upload_success" />
</p>

| ⚠️ Warning                               | 
|------------------------------------------|
| Initially, the ESP32 will start in work mode. To switch to flash mode, you can do so by holding the boot mode button and then pressing the reset button.     |

<p align="center">
  <img width="450" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/getting_started_arduino_windows/device_layout.png" alt="device_layout" />
</p>