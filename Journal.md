# DEC 20-12-2026 03:17 PM 


I am going to write the code first for one button and checking it that it works perfectly or not and the same for next 2 like first code for first one then first two then all three together testing in serial monitor of arduino ide.


# Dec 29 
I am back as I was busy in other projects I was not able to do work on this one but now I will work on this one only SO today I did some work and got the error could be in connection but not in code so my testing code was 



int button = 18;  // Button connected to GPIO 18

void setup() {
  pinMode(button, INPUT_PULLUP);
  Serial.begin(115200);
}

void loop() {

  if (digitalRead(button) == LOW) {
    Serial.println("VEER BHADRA: Button Pressed");
    delay(300);
  }

}


and this will work definitely I will try it tomorrow again.
