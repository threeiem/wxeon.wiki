# Arduino IDE 1.8.8+

The [Arduino IDE 1.8.8+](https://www.arduino.cc/en/Main/Software) is required. Please install it from the download page. Due to the sandbox environment the **Microsoft Store's version of the Arduino IDE is NOT SUPPORTED**.

## ESP8266 Add-On

You will need to install the ESP8266 add-on for Adruino IDE.

* Go to **File** > **Preferences** in menubar
* For **Additional Boards Manager URLs** enter: http://arduino.esp8266.com/stable/package_esp8266com_index.json
* Click the “OK” button

# Visual Studio Code Adruino Extension 

[Visual Studio Code](https://code.visualstudio.com/) (VSCode) and the Arduino extension are available for free from Microsoft. **You must install Arduino IDE version 1.8.8+ for the extension to work** (See above). The Arduino extension can be installed directly from the Marketplace within VSCode by searching for Arduino.

## Installation

### Installation via the Command Pallet

Open VS Code and press **[F1]** or **[Ctrl] + [Shift] + [P]** to open command palette. Select Install Extension and type: **`vscode-arduino`**

### Installation via VSCode Quick Open

Launch VSCode Quick Open **[Ctrl] + [P]** and enter: **`ext install vscode-arduino`**

## Board Manager

Once the Arduino extension is installed you need to download the drivers for the ESP8266 board.

Open the Command Palette **[F1]** or **[Ctrl] + [Shift] + [P]** and type: **`Arduino: Board Manager`**

In the Arduino board manager search for: **`esp8266`**

Click: **`Install`**

# ESP8266 Documentation
For the most up to date documentation on the ESP8266 for Arduino read the [documentation](https://arduino-esp8266.readthedocs.io/en/latest/index.html).

