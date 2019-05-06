# Storage unit and sowing unit

## Fabrication process:
 
Sowing unit: 
A disc was cut out from a 5 mm thick acrylic sheet using laser cutting technique. Two slots of dimensions 5 mm * 5 mm was cut during the laser cutting of the disc. Also two circles were joined on both the sides of the disc so that the seeds do not fall outside the sowing unit. A DC motor of 10 rpm was used to rotate the disc for the dispensing of the seeds one by one. The disc was attached to the motor by the means of a shaft made up of nylon rod having the required depth drilled in it.An additional cover was also made to prevent the seed from falling.

Storage unit:
The storage unit is in the form of a box made up of foam sheet of 3 mm thickness of dimensions 10 cm * 11 cm * 8 cm. It was made to stand by using four bolts of 15 cm length which acted as pillars,and was supported by L clamps. A hole was made and a nylon pipe was attached for the flow of seeds.

## program:

int b1=4,b2=5,c1=6,c2=7,d1=8,d2=9;
char data;
void setup() {
  // put your setup code here, to run once:
Serial.begin(9600);

pinMode(b1,OUTPUT);
pinMode(b2,OUTPUT);
pinMode(c1,OUTPUT);
pinMode(c2,OUTPUT);
pinMode(d1,OUTPUT);
pinMode(d2,OUTPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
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
  digitalWrite(10,HIGH);
digitalWrite(11,LOW);
  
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

![](https://user-images.githubusercontent.com/46896333/57205700-e9a6f780-6fdd-11e9-82d5-2f21b8b88ae0.PNG)