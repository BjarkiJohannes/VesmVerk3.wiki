### 3.1 LCD 

1. 
   1. Myndræna LCD-skjárinn er með eitt stórt pixlanet - Hann getur birt texta en bestur til að sýna myndir. Grafískar LCD skjáir hafa tilhneigingu til að vera stærri, dýrari, erfiðar í notkun og þurfa marga fleiri pinna vegna flækjunnar sem bætt er við.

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


### 3.2 DC motor og Transistors 

1. Kynntu þér eftirfarandi [Motors and Motion](https://www.instructables.com/lesson/Motors-and-Motion/)
og [Transistors](https://www.instructables.com/lesson/Transistors/) og svaraðu eftirfarandi spurningum:

   1. Hvernig er skrefmótor (e. stepper motor) ólíkur hefðbundnum DC mótor?Skrefamóturinn starfar í opinni lykkju en jafnstraumsmótor starfar í lokuðum lykkju. Stíga er auðvelt að stjórna með örgjörvum og öðrum stjórnbúnaði. Eftirlit með DC mótor er ekki auðvelt.
   1. Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor? Servo mótorinn samanstendur af þriggja víra kerfum sem kallast Power, Ground og Control en DC mótor er tveggja víra kerfi sem kallast Power og Ground. Servo mótor er samsettur af fjórum hlutum DC mótor, gírbúnaði, stjórnrás og stöðuskynjara. DC mótor samanstendur ekki af neinum samsetningum.
   1. Hvernig er hægt að stjórna í hvora áttina DC mótor snýst? Einfaldlega sagt, DC mótorar geta snúið í hvora átt (réttsælis eða rangsælis) og hægt er að stjórna þeim með því að snúa pólun beittu spennunnar. Strangt til tekið geta hreyflarnir í raun búið til kraft í báðar áttir.   
   1. Hvað gerir transistor? transistor er lítill rafræn hluti sem getur unnið tvö mismunandi störf. Það getur virkað annað hvort sem magnari eða rofi: Þegar það virkar sem magnari tekur hann inn örlítinn rafstraum í öðrum endanum (inngangsstraumur) og framleiðir mun stærri rafstraum (framleiðslustraumur) í hinum
   1. Hver er munurinn á NPN og PNP transistorum? Helsti munurinn á NPN og PNP transistor er að NPN transistor kveikir á þegar straumurinn streymir um grunn transistor. Í þessari tegund transistor rennur straumurinn frá safninum (C) til sendisins (E). PNP transistor kveikir á, þegar enginn straumur er í botni transistor

1. Fylgdu [Lesson 13. DC Motors](https://learn.adafruit.com/adafruit-arduino-lesson-13-dc-motors) og settu hann upp í TinkerCad.
link = [Tinkercad verkefni set upp](https://www.tinkercad.com/things/07qtSugkDkY-swanky-stantia-wolt/editel?tenant=circuits?sharecode=EoTC1Uj9sKK7GoJij97s7iXGADpZ6f57xxPpkp25OlY)

1. Svaraðu eftirfarandi spurningum:

   1. Afhverju þurfum við að nota PWM pinna til að stýra DC mótor? hraðastýring virkar á púlsbreidd mótunar með því að keyra mótorinn með röð af „ON-OFF“ púlsa og breyta vinnuskipti, brot tímans sem framleiðsla spenna er „ON“ samanborið við þegar það er “OFF” “, Á púlsunum meðan tíðnin er stöðug.
   1. Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor í _Lesson 13. DC Motors_? Þegar þú slekkur á vélinni færðu neikvæða spennu sem getur skemmt Arduino eða smári. Díóðinn ver gegn þessu með því að stytta slíka öfugstraum frá mótornum. Þegar þú slekkur á vélinni færðu neikvæða spennu sem getur skemmt Arduino eða transistor. Díóðinn verndar gegn þessu með því að shorta slíkan öfugan straum frá mótornum.

1. Fylgdu [Lesson 13. DC Motors](https://learn.adafruit.com/adafruit-arduino-lesson-13-dc-motors) verklega með brauðbretti, DC motor og íhlutum.



### 3.3 DC motor og H-Bridge (5%)

1. Fylgdu [Lesson 15. DC Motor Reversing](https://learn.adafruit.com/adafruit-arduino-lesson-15-dc-motor-reversing) og settu hann upp í:
   1. TinkerCad = [Tinkercad link](https://www.tinkercad.com/things/bj0JTXJzY0l-grand-trug-lappi/editel?tenant=circuits?sharecode=Mq75WDGoPvF1oXbn7csMTwN6jsKuQJzef578jy9YBJY)
   1. Verklega. ég á ekki alla partana sem þarf til að klára þetta!

1. Lestu þér til um [L293D H-Bridge](https://maker.pro/custom/projects/all-you-need-to-know-about-l293d) og svaraðu eftirfarandi spurningum:

   1. Hvað er hægt að gera með L293D? L293D er 16 pinna Motor Driver IC sem getur stjórnað mengi tveggja DC mótora samtímis í hvaða átt sem er.
   1. Hver er munurinn á L293 or L293D? Helsti munurinn á L293 og L293D er, D í L293D gefur til kynna (Output Clamp Diodes) sem þýðir að við þurfum ekki að bæta við neinum ytri íhlutum. En ef þú ert að nota L293 verður að bæta við utanaðkomandi díóða. Þessi díóða er notuð við Inductive Transient Suppression
   1. Í lesson 15 er eftirfarandi kóðabútur, útskýrðu hann útfrá H-Bridge:
Í fyrsta lagi er hraðinn stilltur með því að nota analogWrite til að virkja pinnann. Kveikjupinna L293 kveikir eða slökktir aðeins á mótornum, óháð því hvað in1 og in2 pinnar L293 eru stilltir á.

Til að stjórna stefnu mótorsins verður að stilla pinna í1 og in2 á gagnstætt gildi.

Ef in1 er HÆG og in2 er LÁG, mun mótorinn snúast á einn veg, ef á hinn bóginn er in1 LÁG og in2 HÆG, þá mun mótorinn snúast í gagnstæða átt.

'!' skipun þýðir 'ekki'. Þannig að fyrsta digitalWrite skipunin fyrir in1 setur það á hið gagnstæða af öllu því sem gildi 'öfugt' er, þannig að ef öfugt er HÆTT þá stillir það á LÁTT og öfugt.

Önnur digitalWrite fyrir 'in2' stillir pinnann á það sem gildi 'öfugs' er. Þetta þýðir að það verður alltaf öfugt við hvað sem er í1.

   ```
   void setMotor(int speed, boolean reverse)
   {
     analogWrite(enablePin, speed);
     digitalWrite(in1Pin, ! reverse);
     digitalWrite(in2Pin, reverse);
   }
   ```
   1. L293D er með tvo +V pinna (8 and 16), útskýrðu þá.
L293D er með tvo + V pinna (8 og 16). Pinninn + Vmotor (8) veitir afl fyrir mótorana og + V (16) fyrir chips logic.

  
1. Lestu þér til um [mismunandi tegundir mótora](https://learn.adafruit.com/adafruit-motor-selection-guide/types-of-motors) og horfðu á þessi [tvö myndbönd](https://www.youtube.com/playlist?list=PLRIGIzu0Z7KlYY6FyZ0_Y0ZmVFyAvtDO0). <br>
Nefndu i hvaða tilfellum (komdu með dæmi) eftirfarandi mótorgerðir væru notaðar og afhverju:
   1. Brushed DC Motor. DC mótorar eru algengastir. Þessir mótarar nota  segull til að framleiða stator field. Þau eru venjulega notuð í rafmagns bíla, tæki og fleira.
   1. Brushless DC motor. brushless Dc motor eru fyrst og fremst notaðir til að stjórna hreyfingum, staðsetningar- eða virkjakerfi. 
   1. Stepper motor. stepper mótor er notaður fyrir nákvæma staðsetningu með mótor, svo sem harða diska, vélfærafræði, loftnet, sjónauka og sum leikföng.
      