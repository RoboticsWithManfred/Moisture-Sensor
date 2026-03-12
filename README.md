//# Moisture-Sensor
//The Moisture sensor code that can be both used with an arduino and the ESP 32.
//This is a soil moisture sensor code using GPIO pin 14 with the Analog and Digital pin
//Analog Code

#define MOISTURE_PIN 14

void setup() {
  Serial.begin(115200);
  pinMode(MOISTURE_PIN, INPUT);
}

void loop() {

  int moistureValue = analogRead(MOISTURE_PIN);

  Serial.print("Moisture Value: ");
  Serial.println(moistureValue);

  if (moistureValue > 2500) {
    Serial.println("Soil is DRY");
  }
  else {
    Serial.println("Soil is WET");
  }

  delay(1000);
}

//Digital code

/*#define MOISTURE_PIN 14

void setup() {
  Serial.begin(115200);
  pinMode(MOISTURE_PIN, INPUT);
}

void loop() {

  int moistureState = digitalRead(MOISTURE_PIN);

  if (moistureState == HIGH) {
    Serial.println("Soil is DRY");
  }
  else {
    Serial.println("Soil is WET");
  }

  delay(1000);
}*/
