# Example code for control LED

To control the LED status, you need to define digital pinout IO12 for the run LED.

```C++
// define led according to pin diagram
#define STATUS_LED 12

void setup() {
  // initialize digital pin status led as an output
  pinMode(STATUS_LED, OUTPUT);
}

void loop() {
  digitalWrite(STATUS_LED, HIGH);   // turn the status LED on
  delay(1000);                      // wait for a second
  digitalWrite(STATUS_LED, LOW);    // turn the status LED off
  delay(1000);                      // wait for a second
}
```

<p align="center">
  <b>Example LED blink</b><br><br>
  <img width="200" src="https://raw.githubusercontent.com/wirelesscrafters/Documents/main/images/arduino_blink_led/led_blink.gif" alt="blinkLED" />
</p>