# Example code for control LED

To control the power LED and run LED status, you need to define pinout number 2 for the power LED and 3 for the run LED.

```C++
// define led according to pin diagram
#define POWER_LED 2
#define STATUS_LED 3

void setup() {
  // initialize digital pin power led as an output
  pinMode(POWER_LED, OUTPUT);
  // initialize digital pin status led as an output
  pinMode(STATUS_LED, OUTPUT);
}

void loop() {
  digitalWrite(POWER_LED, HIGH);    // turn the power LED on
  digitalWrite(STATUS_LED, HIGH);   // turn the status LED on
  delay(1000);                      // wait for a second
  digitalWrite(POWER_LED, LOW);     // turn the power LED off
  digitalWrite(STATUS_LED, LOW);    // turn the status LED off
  delay(1000);                      // wait for a second
}
```

<p align="center">
  <b>Example LED blink</b><br><br>
  <img width="200" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/arduino_blink_led/led_blink.gif" alt="blinkLED" />
</p>