**My code**  
 #include `<OneWire.h>` // Includes the library for 1-Wire devices  
 #include `<DallasTemperature.h>` // Includes library for the temperature sensor  


// INSTANCE VARIABLES  

float sensorTemp; // Initializes the variable for the temperature sensor read in Fahrenheit  
float sensorTempC; // Initializes the variable for the temperature sensor read in Celsius  
int motorPin = A0;  
int blinkPin = 13;  
int desiredTemp = 71; // Defines the value for the desired temp of the water (F)  

int watertime = 3000; // how long to water in miliseconds  
//int waittime = 5000; // how long to wait between watering  
int prime = 5000;  

// Used to locate the temperature sensor   
 #define ONE_WIRE_BUS 2  
OneWire oneWire(ONE_WIRE_BUS);  
DallasTemperature sensors(&oneWire);  

DeviceAddress insideThermometer = {0x28, 0x6F, 0x37, 0xA3, 0x06, 0x00, 0x00, 0xDC};  

// Arduino setup method  
void setup() {  

  // Defines all pin modes  
  pinMode(motorPin, OUTPUT);    
  pinMode(blinkPin, OUTPUT);  
  

  // Sets the resolution for the temperature sensor  
  Serial.begin(9600);  
  sensors.begin();  
  sensors.setResolution(insideThermometer, 10);  

}  

// Arduino loop method    
void loop() {  
  priming();  
  while(1){  
    measureTemp();  
  }  
}  
  

// Measures the temperature of the water using the temperature sensor  
void measureTemp() {  
  sensors.requestTemperatures();  
  sensorTempC = sensors.getTempC(insideThermometer);  
  sensorTemp = DallasTemperature::toFahrenheit(sensorTempC);  
  Serial.println(sensorTemp );  
  delay(3000);  
  motor();  
}  

//Turns motor on when temp is less than desired  
void motor() {  
  if (sensorTemp < desiredTemp - 1) {  
    digitalWrite(motorPin, HIGH);  
    digitalWrite(blinkPin, HIGH);  
    delay(watertime);  
    digitalWrite(motorPin, LOW);  
    digitalWrite(blinkPin, LOW);  
  }  
  else {  
    digitalWrite(motorPin, LOW);  
    digitalWrite(blinkPin, LOW);  
  }  
}  
void priming()  
{  
 digitalWrite(motorPin, HIGH);  
  digitalWrite(blinkPin, HIGH);  
  delay(prime);  
  digitalWrite(motorPin, LOW);  
  digitalWrite(blinkPin, LOW);  
}  

