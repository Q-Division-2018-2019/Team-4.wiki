# Movement sub-system

## Fabrication plan:

A metallic base of dimension 17 cm * 22 cm was taken. Holes of particular diameter was drilled at appropriate places. Then we attached L-clamps for holding the DC motors. Wheels were attached to the motors . Finally all the electrical connections were made which resulted in the completion of sprint 1.

## Interaction aspect:


A bluetooth module was used for the interaction between the chassis and the wheel. A suitable program was written for the controlling the motors which were used for the motion of the bot using the bluetooth module. An app was created in MIT app inventor software for the same.

## Program :

int b1=4,b2=5,c1=6,c2=7,d1=8,d2=9;

char data;

void setup() 
{
 
Serial.begin(9600);

pinMode(b1,OUTPUT);

pinMode(b2,OUTPUT);

pinMode(c1,OUTPUT);

pinMode(c2,OUTPUT);

pinMode(d1,OUTPUT);

pinMode(d2,OUTPUT);

}

void loop() {
  
data=Serial.read();

  if(data=='0')
{
 
digitalWrite(b1,HIGH);

digitalWrite(b2,LOW);

digitalWrite(c1,HIGH);

digitalWrite(c2,LOW);

digitalWrite(d1,HIGH);

digitalWrite(d2,LOW);


}
else if(data=='1')
{ 
digitalWrite(10,HIGH);

digitalWrite(11,LOW);

digitalWrite(b1,LOW);

digitalWrite(b2,HIGH);

digitalWrite(c1,LOW);

digitalWrite(c2,HIGH);

digitalWrite(d1,LOW);

digitalWrite(d2,HIGH);

}
else if (data=='3')
{  
digitalWrite(b1,HIGH);

digitalWrite(b2,LOW);

digitalWrite(c1,LOW);

digitalWrite(c2,LOW);

digitalWrite(d1,HIGH);

digitalWrite(d2,LOW);
}
else if(data=='2')
{  
digitalWrite(b2,LOW);

digitalWrite(b1,LOW);

digitalWrite(c1,HIGH);

digitalWrite(c2,LOW);

digitalWrite(d1,LOW);

digitalWrite(d2,LOW);
}
else if(data=='4')
{
  Serial.println("STOP");
   
digitalWrite(b2,LOW);

digitalWrite(b1,LOW);

digitalWrite(c1,LOW);

digitalWrite(c2,LOW);

digitalWrite(d1,LOW);

digitalWrite(d2,LOW);

}


}

## Picture


![](https://user-images.githubusercontent.com/46896333/57205695-e4e24380-6fdd-11e9-86d9-e2e96c67f356.PNG)