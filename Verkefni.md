### 3.1 LCD 

1. 
   1. Hver ristur af pixlum. Berðu þetta saman við myndræna LCD eins og eftirfarandi: Myndræna LCD-skjárinn er með eitt stórt pixlanet - Hann getur birt texta en bestur til að sýna myndir. Grafískar LCD skjáir hafa tilhneigingu til að vera stærri, dýrari, erfiðar í notkun og þurfa marga fleiri pinna vegna flækjunnar sem bætt er við.

   1. Register Select (RS) pinninn (pinna 4) á HD44780 LCD er pinninn sem gerir notanda kleift að velja kennsluhátt eða eðli stillingar á LCD. Það fer eftir því hvaða háttur er valinn, gögnin á 8 gagnapinna (D0-D7) eru meðhöndluð annað hvort sem leiðbeiningar eða stafagögn

   1. Við að búa til hlutinn verðum við einnig að skilgreina pinna tengingarnar fyrir sex pinnana ... Þessi aðgerð er sjaldan (ef nokkru sinni) notuð og er því ekki með í sjálfgefinni uppsetningu bókasafnsins. ... vertu sérstaklega viss um að RW er tengdur við jörðu.

   1. 32 
   1. Það er fljótlegra að nota 8 bita ham þar sem það tekur helmingi lengri tíma að nota 4 bita ham. Vegna þess að í 8-bita ham skrifarðu gögnin í einu. Samt sem áður, í 4-bita ham þarftu að skipta bæti í 2 fitu, færa einn þeirra 4 bita til hægri og framkvæma 2 skrifaðgerðir.

Svo, 4-bita stillingin er oft notuð til að vista I / O pinna. En 8-bita hamur er best notaður þegar hraðinn er krafist í forriti og að minnsta kosti 10 I / O pinnar eru tiltækir.

1. breyttu kóðanum þannig að hann birtir nafnið þitt í línu 1 og settu dagsetningu í línu 2.


`#include <LiquidCrystal.h>`
`LiquidCrystal lcd(12, 11, 5, 4, 3, 2);`
`void setup() `
`{`
	`lcd.begin(16, 2);`

	
	`lcd.clear();`
`}`

`void loop() `
`{`
	
	`lcd.print(" Bjarki Jóhannes");`

	`lcd.setCursor(0, 1);`
	
	`lcd.print(" 4/1/2020");`


#### Aukaverkefni (valkvæmt).
* Skoðaðu eftirfarandi [LCD kóðasýnidæmi](https://github.com/GunnarThorunnarson/VESM2VT05BU/blob/master/PowerSupplyLearningKitforUNO/Lesson%209%20LCD1602/code/LCD1602/LCD1602.ino). Hvers vegna er talan 26 notuð í for lykkjunum?
* Hvers vegna að nota 8 data pinna (DO - D7) þegar hægt er að nota aðeins 4 data pinna? 
* [Arduino Lesson 12. LCD Displays - Part 2](https://learn.adafruit.com/adafruit-arduino-lesson-12-lcd-displays-part-2)


### 3.2 DC motor og Transistors (5%)

1. Kynntu þér eftirfarandi [Motors and Motion](https://www.instructables.com/lesson/Motors-and-Motion/)
og [Transistors](https://www.instructables.com/lesson/Transistors/) og svaraðu eftirfarandi spurningum:

   1. Hvernig er skrefmótor (e. stepper motor) ólíkur hefðbundnum DC mótor? 
   1. Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor? 
   1. Hvernig er hægt að stjórna í hvora áttina DC mótor snýst?    
   1. Hvað gerir transistor?
   1. Hver er munurinn á NPN og PNP transistorum?

1. Fylgdu [Lesson 13. DC Motors](https://learn.adafruit.com/adafruit-arduino-lesson-13-dc-motors) og settu hann upp í TinkerCad.

1. Svaraðu eftirfarandi spurningum:

   1. Afhverju þurfum við að nota PWM pinna til að stýra DC mótor?
   1. Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor í _Lesson 13. DC Motors_?

1. Fylgdu [Lesson 13. DC Motors](https://learn.adafruit.com/adafruit-arduino-lesson-13-dc-motors) verklega með brauðbretti, DC motor og íhlutum.



### 3.3 DC motor og H-Bridge (5%)

1. Fylgdu [Lesson 15. DC Motor Reversing](https://learn.adafruit.com/adafruit-arduino-lesson-15-dc-motor-reversing) og settu hann upp í:
   1. TinkerCad
   1. Verklega

1. Lestu þér til um [L293D H-Bridge](https://maker.pro/custom/projects/all-you-need-to-know-about-l293d) og svaraðu eftirfarandi spurningum:

   1. Hvað er hægt að gera með L293D?
   1. Hver er munurinn á L293 or L293D?
   1. Í lesson 15 er eftirfarandi kóðabútur, útskýrðu hann útfrá H-Bridge
   ```
   void setMotor(int speed, boolean reverse)
   {
     analogWrite(enablePin, speed);
     digitalWrite(in1Pin, ! reverse);
     digitalWrite(in2Pin, reverse);
   }
   ```
   1. L293D er með tvo +V pinna (8 and 16), útskýrðu þá.
  
1. Lestu þér til um [mismunandi tegundir mótora](https://learn.adafruit.com/adafruit-motor-selection-guide/types-of-motors) og horfðu á þessi [tvö myndbönd](https://www.youtube.com/playlist?list=PLRIGIzu0Z7KlYY6FyZ0_Y0ZmVFyAvtDO0). <br>
Nefndu i hvaða tilfellum (komdu með dæmi) eftirfarandi mótorgerðir væru notaðar og afhverju:
   1. Brushed DC Motor.
   1. Brushless DC motor.
   1. Stepper motor.
      