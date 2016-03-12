    ` `void setup() {``
        ``//macro setup to make the code more usable on several platforms``
        ``#define LED_1 13 ``
        ``#define LED_2 12 ``
        ``#define LED_3 8``
        ``#define LED_4 7 ``
        ``#define LED_5 4 ``
        ``#define Analog_IN A0 ``
        ``// put your setup code here, to run once:``
      `**`Serial.begin(9600); `**`
  
      ``//setting up input and output pins here``
      ``pinMode(LED_1, OUTPUT); ``
      ``pinMode(LED_2, OUTPUT);``
      ``pinMode(LED_3, OUTPUT);``
      ``pinMode(LED_4, OUTPUT);``
      ``pinMode(LED_5, OUTPUT); ``
      ``pinMode(Analog_IN, INPUT); ``
      ``}``
  
  
      ``void loop() {``
        ``// put your main code here, to run repeatedly:``
  
     `** `int muscleOutput = analogRead(Analog_IN);`**`
      `**`float convertVoltage = muscleOutput *(5.0/1023.0); `**`
      `**`Serial.println(convertVoltage); `**`

      ``if(convertVoltage > 0.25){``
        ``digitalWrite(LED_1, HIGH);``
        ``}``
        ``else {``
          ``digitalWrite(LED_1, LOW); ``
          ``}``

      ``if(convertVoltage > 1){``
        ``digitalWrite(LED_2, HIGH);``
        ``}``
        ``else {``
          ``digitalWrite(LED_2, LOW); ``
          ``}``

      ``if(convertVoltage > 1.75){``
    ``digitalWrite(LED_3, HIGH);``
    ``}``
    ``else {``
      ``digitalWrite(LED_3, LOW); ``
      ``}``

      ``if(convertVoltage > 2.5){``
    ``digitalWrite(LED_4, HIGH);``
    ``}``
    ``else {``
      ``digitalWrite(LED_4, LOW); ``
      ``}``

      ``if(convertVoltage > 3.1){``
    ``digitalWrite(LED_5, HIGH);``
    ``}``
    ``else {``
      ``digitalWrite(LED_5, LOW); ``
      ``}``
      
  ``}``

`The BOLD (**text**) is shown to highlight the code that was based off of the Arduino sample code that I used to begin this project and is not my original code. 