Tinkercad: https://imageshack.com/a/img923/716/3jOTJM.png

schematic: https://imageshack.com/a/img924/1526/qJeTUL.png

Parts list: https://files.acrobat.com/a/preview/3d32acbd-9101-4a65-a570-cf09a83b86a4

`#define NOTE_C5  523 
#define NOTE_D5  587
#define NOTE_F5  698
#define NOTE_G5  784

int RLED=2,GLED=3,BLED=4;
int Rbtn=8,Gbtn=9,Bbtn=10;
int buzzer=11;
int num; //variable for random number
int sequence[20],input[20],rounds=1; //array for the right order,input, variable for the number of rounds
int x;
int roundtest;

void setup(){
  pinMode(Rbtn,INPUT);  
  pinMode(Gbtn,INPUT);  
  pinMode(Bbtn,INPUT);
  
  pinMode(RLED,OUTPUT); 
  pinMode(GLED,OUTPUT); 
  pinMode(BLED,OUTPUT);
  
  pinMode(buzzer,OUTPUT);
  
  digitalWrite(RLED,0); 
  digitalWrite(GLED,0); 
  digitalWrite(BLED,0);
  
  randomSeed(analogRead(0)); 
}

void Ron(){  //turn on the red LED and make a noise "DO"
  digitalWrite(RLED,1); 
  tone(buzzer,NOTE_C5,250); 
  delay(250); 
  digitalWrite(RLED,0); 
  noTone(buzzer); 
}

void Gon(){  //turn on the green LED and make a noise "pa"
  digitalWrite(GLED,1); 
  tone(buzzer,NOTE_F5,250); 
  delay(250); 
  digitalWrite(GLED,0); 
  noTone(buzzer); 
}

void Bon(){  //turn on the blue LED and make a noise "sol"
  digitalWrite(BLED,1);
  tone(buzzer,NOTE_G5,250);
  delay(250);
  digitalWrite(BLED,0);
  noTone(buzzer); 
}

void fail(){  //indicates failure by turning every LED  and making a long sound
  digitalWrite(RLED,1);
  digitalWrite(GLED,1);
  digitalWrite(BLED,1);
  
  tone(buzzer,NOTE_D5,3000);
  delay(2000);
  noTone(buzzer);
 
  digitalWrite(RLED,0);
  digitalWrite(GLED,0);
  digitalWrite(BLED,0);
}

void loop(){
  for(int i=0;i<rounds;i++){ //blink the led for the number of rounds
    num=random(2,5); //set variable 'num' as a random number between 2 and 4 
    if(num==2){
      sequence[i]=2;
      Ron(); 
    }
    else if(num==3){ 
      sequence[i]=3;
      Gon(); 
    }
    else if(num==4){
      sequence[i]=4;
      Bon(); 
    }
    
    delay(1000); // delay for distinguish the sound
  }
  //
  for(int i=0; i<rounds; i++){//user input
    while(!digitalRead(Rbtn)&&!digitalRead(Gbtn)&&!digitalRead(Bbtn)); //wait for switch input
    if(digitalRead(Rbtn)){  //When the red button is pressed
      input[i]=2; 
      Ron();
    }
    else if(digitalRead(Gbtn)){  //When the green button is pressed 
      input[i]=3; 
      Gon(); 
    }
    else if(digitalRead(Bbtn)){  //When the blue button is pressed 
      input[i]=4; 
      Bon(); 
    }
    
    delay(100); //prevent chattering
    while(digitalRead(Rbtn)||digitalRead(Gbtn)||digitalRead(Bbtn)); // wait until no switches are pressed
    delay(100); //prevent chattering
  }
  
  x=0; 
  roundtest=1;
  
  while((x<rounds)&&roundtest){ 
    if(sequence[x]==input[x]){  //compare inputs and correct answers one by one 
      x++;         
    } 
    else { //fail
      roundtest=0;
      } 
  }
  
  if(roundtest){// success
    if(++rounds>=20){ //If players win, notify them that they are successful by blinking all the lights, then start the new game
      rounds=1; 
      Ron(); 
      Gon(); 
      Bon(); 
      Ron(); 
      Gon();                                                                                                                                                                                                                 
      Bon(); 
      
    } 
  }
  else{ //fail
    rounds=1; // start the new game 
    fail();  //indicates failure
  } 
  
  delay(2000);
}`

