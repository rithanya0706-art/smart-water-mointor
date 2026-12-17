
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <OneWire.h>
#include <DallasTemperature.h>

#define TEMP_PIN 2

LiquidCrystal_I2C lcd(0x27, 16, 2);

OneWire oneWire(TEMP_PIN);
DallasTemperature sensors(&oneWire);

void setup() {
  Serial.begin(9600);

  lcd.init();
  lcd.backlight();

  sensors.begin();

  lcd.setCursor(0, 0);
  lcd.print("Water Quality");
  lcd.setCursor(0, 1);
  lcd.print("Monitoring...");
  delay(2000);
}

void loop() {
  int phValue = analogRead(A0);
  int tdsValue = analogRead(A1);
  int turbidityValue = analogRead(A2);

  sensors.requestTemperatures();
  float temperature = sensors.getTempCByIndex(0);

  // LCD Screen 1
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("pH Input:");
  lcd.print(phValue);

  lcd.setCursor(0, 1);
  lcd.print("TDS Input:");
  lcd.print(tdsValue);

  delay(2500);

  // LCD Screen 2
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Turbidity:");
  lcd.print(turbidityValue);

  lcd.setCursor(0, 1);
  lcd.print("Temp:");
  lcd.print(temperature, 1);
  lcd.print(" C");

  delay(2500);
}
