Welcome to the Group-5-Final-Project wiki! Here is the code for our final Project! 

int duration2[] = { 100, 200, 100, 200, 100, 400, 100, 100, 100, 100, 200, 100, 500 };


int duration[] = { 100, 100, 100, 300, 100, 300 };

int buttonpin[] = { 2, 3, 4 }; //Pins connected to the buttons
int ledpin[] = { 8, 9, 10 }; //Pins connected to the LEDs 
int turn = 0; //Turn Counter 
int buttonState = 0; //Check the buttons push state 
int randomArray[20]; //Array that can store up to 100 values 
int inputArray[20]; //Array that can store up to 100 values

const int buzzer = 12; //buzzer pin
int tonebuzzer[] = {261,329,392,261,329,392,261,329,392};
void setup() {

  pinMode(buzzer,OUTPUT);//sets buzzer as output
  
  for (int x = 0; x < 3; x++) {
    pinMode(ledpin[x], OUTPUT);    //Sets LED pins as outputs
  }
  for (int x = 0; x < 3; x++) {
    pinMode(buttonpin[x], INPUT); //Sets button pins as inputs
    digitalWrite(buttonpin[x], HIGH); //Sets button pins high
  }

  //Initiation of the game
  randomSeed(analogRead(0));
  for (int th = 0; th < 9; th++) {
    tone(buzzer, tonebuzzer[th]); //plays tone associated with x
    if (th == 0 || th == 3 || th == 6) {
      digitalWrite(ledpin[0], HIGH);  //Sets the LED at pin 8 to on
    }
    if (th == 1 || th == 4 || th == 7) {
      digitalWrite(ledpin[1], HIGH);  //Sets the LED at pin 9 to on
    }
    if (th == 2 || th == 5 || th == 8) {
      digitalWrite(ledpin[2], HIGH);  //Sets the LED at pin 10 to on
    }

    delay(duration2[th]);
    noTone(buzzer); //shuts off buzzer
    digitalWrite(ledpin[0], LOW);    //Sets all of the LEDs to off
    digitalWrite(ledpin[1], LOW);    //
    digitalWrite(ledpin[2], LOW);    //
    delay(25);
  }
  delay(1000);
}

//Initiates the random led sequence
void loop() {
  for (int y = 0; y <= 19; y++) {
    digitalWrite(ledpin[0], HIGH);    //Flashes the LEDs high
    digitalWrite(ledpin[1], HIGH);    //and low to tell the
    digitalWrite(ledpin[2], HIGH);    //user that a new game

    for (int th = 0; th < 6; th++) {
      
      delay(duration[th]);
      
      delay(25);
    }

    digitalWrite(ledpin[0], LOW);
    digitalWrite(ledpin[1], LOW);
    digitalWrite(ledpin[2], LOW);
    delay(1000);



    for (int y = turn; y <= turn; y++) {
      
      randomArray[y] = random(1, 4);

      for (int x = 0; x <= turn; x++) {
        
          for (int y = 0; y < 3; y++) {
            if (randomArray[x] == 1 && ledpin[y] == 8) {
              digitalWrite(ledpin[y], HIGH);
              tone(buzzer, 261);
              delay(400);
              noTone(buzzer);
              digitalWrite(ledpin[y], LOW);
              delay(100);
            }
            if (randomArray[x] == 2 && ledpin[y] == 9) {
              digitalWrite(ledpin[y], HIGH);
              tone(buzzer, 329);
              delay(400);
              noTone(buzzer);
              digitalWrite(ledpin[y], LOW);
              delay(100);
            }
            if (randomArray[x] == 3 && ledpin[y] == 10) {
              digitalWrite(ledpin[y], HIGH);
              tone(buzzer, 392);
              delay(400);
              noTone(buzzer);
              digitalWrite(ledpin[y], LOW);
              delay(100);
            }
          }
      }
    }
    input();
  }
}

void input() {
  for (int x = 0; x <= turn;) {
    for (int y = 0; y < 3; y++) {
      buttonState = digitalRead(buttonpin[y]);
      if (buttonState == LOW && buttonpin[y] == 2) {
        digitalWrite(ledpin[0], HIGH);
        tone(buzzer, 261);
        delay(200);
        noTone(buzzer);
        digitalWrite(ledpin[0], LOW);

        inputArray[x] = 1;
        delay(250);
        
        
        if (inputArray[x] != randomArray[x]) {
          fail();
        }
        x++;
      }

      if (buttonState == LOW && buttonpin[y] == 3) {
        digitalWrite(ledpin[1], HIGH);
        tone(buzzer, 329);
        delay(200);
        noTone(buzzer);
        digitalWrite(ledpin[1], LOW);

        inputArray[x] = 2;
        delay(250);
        
        
        if (inputArray[x] != randomArray[x]) {
          fail();
        }
        x++;
      }
      if (buttonState == LOW && buttonpin[y] == 4) {
        digitalWrite(ledpin[2], HIGH);
        tone(buzzer, 392);
        delay(200);
        noTone(buzzer);
        digitalWrite(ledpin[2], LOW);

        inputArray[x] = 3;
        delay(250);
        
        
        if (inputArray[x] != randomArray[x]) {
          fail();
        }
        x++;
      }
    }
  }
  delay(500);
  turn++;
}

void fail() {
  for (int y = 0; y <= 1; y++) {
    digitalWrite(ledpin[0], HIGH);
    digitalWrite(ledpin[1], HIGH);
    digitalWrite(ledpin[2], HIGH);
    tone(buzzer, 100);
    delay(200);
    digitalWrite(ledpin[0], LOW);
    digitalWrite(ledpin[1], LOW);
    digitalWrite(ledpin[2], LOW);
    noTone(buzzer);
    delay(200);
  }
  delay(500);
  turn = -1;
}

