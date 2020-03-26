## Verkefni 3.1
* Hver er helsti munurinn á Character LCDs og Graphical LCDs?  
Character LCD hafa miklu minni af pixelum, 32 lítil box sem hafa akkúrat nóg pláss til að sýna stafi og er mjög góður í því  en graphical LCDs hafa miklu fleiri pixela (128x64) og er betra að nota til þess að sýna einhverskonar myndir og eru miklu flóknari út af því.

* Hvað gerir RS pinninn á LCD?  
RS stendur fyrir register select og með honum geturðu valið hvort að þú vilt nota instruction mode eða character mode á LCD skjánum þínum og þú velur þá með því að hafa annaðhvort á low sem er instruction mode eða high sem er character mode. Instruction mode notarðu þegar þú vilt gera hluti eins og að hreinsa skjáinn eða hreyfa bendilinn. Character mode notarðu þegar að þú vilt skrifa eitthvað á skjáinn bara eins og stafinn "a".

* Afhverju þarf að tengja RW pinna í jörð ef við erum ekki að nota hann?  
RW stendur fyrir read/write og hann gerir akkúrat það, leyfir manni annaðhvort að skrifa á skjáinn (write) eða lesa af skjánum (read). Við þurfum að tengja hann til þess að geta skrifað á skjáinn og tengjum hann þá á low og þurfum ekki að gera neitt annað en í mjög fáum tilfellum ef við viljum lesa frá skjánum þá látum við pinnann á high.

* Hvað er hægt að birta marga stafi í LCD1602?  
LCD1602 notar 16x2 af gridum sem hafa nokkra pixela sem hægt er að skrifa stafi í og þá er hægt að skrifa samtals 32 stafi í einu.

* Ahverju þarf að stýra LCD1602 með nokkrum pinnum (4 eða 8) á sama tíma? útskýrðu!
Til að senda upplýsingar á skjáinn þarf allavega að nota 4 pinna því þá ertu að nota 4-bit upplýsingar og þú getur bara ekki notað hægari upplýsingar en það. Ef þú notar ekki 8 pinna eða 8-bit upplýsingar þá þurfa fleiri upplýsingar að koma í gegnum þessa fjóra pinna heldur en að myndu koma í gegnum 8 pinna svo að ef þú tengir 4 pinna þá verður það hægvirkara en mun alveg virka. Skjárinn notar 8-bit en 4-bit virker líka því að upplýsingar sem við sendum á skjáinn eins og eitthvað ASCII value sem eru 8 binary tölur svo ef þú notar alla 8 pinnana þá fara upplýsingarnar bara mjög fljótlega því þú sendir allar 8 binary tölurnar í einu en ef þú notar bara 4-bit þá þarf að skipta ASCII value-inu í tvennt og senda upplýsingarnar fjórar í einu sem að gerir það hægvirkara.
* [Tinkercad hönnun](https://www.tinkercad.com/things/5ctg9kI1CYu-verkefni-31)
* [Verkleg hönnun](https://github.com/SiggiMatti/Verkefni3-VESM2/blob/master/IMG_3980385.MOV)
* [Kóðaskrá](https://github.com/SiggiMatti/Verkefni3-VESM2/blob/master/lcd-verkefni-3.1/led-verkefni-3.1.ino)  

## Verkefni 3.2
* Hvernig er skrefmótor (e. stepper motor) ólíkur hefðbundnum DC mótor?  
Þú getur ekki stillt stöðu DC motors og getur ekki hafið neinar litlar stillingar heldur snýst hann bara ef hann hefur rafmagn og stoppar þegar hann hefur það ekki. Þú hefur miklu meiri stjórn yfir stepper motor og þú getur gert litlar stillingar eins og að láta hann snúast 10 gráður til dæmis.  
* Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor?  
Servo motors þurfa merki frá microcontroller eins og Arduino og geta bara snúsit 180 gráður og þú getur stillt stöðu hans en hún er ekki alveg nákvæm og þú getur valið hversu hratt mótorinn snýst. DC motor er ekki svona og bara annaðhvort snýst eða ekki.  
* Hvernig er hægt að stjórna í hvora áttina DC mótor snýst?  
Þú einfaldlega breytir vírnum sem tengist í 5V í ground og vírnum sem tenigst í ground í 5V.  
* Hvað gerir transistor?  
Transistor tekur inn straum og gerir hann sterkari. Transistorar leyfa rafmagni líka bara að fara í gegnum eina hlið og koma úr hinni svo straumurinn kemst ekki fram og til baka.  
* Hver er munurinn á NPN og PNP transistorum?  
NPN er kveiktur þegar að það er gefið straum til hans en PNP gerir akkúrat öfugt við þetta og er kveiktur þegar það er enignn straumur hjá honum.  
* Afhverju þurfum við að nota PWM pinna til að stýra DC mótor?  
Því þá getum við valið hversu sterkan straum við viljum gefa út frá PWM pinnanum og þá getum við stjórnað hverus hratt mótorinn fer.  
* Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor í Lesson 13. DC Motors?  
Transistorinn stjórnar kraftinum til mótorsins, diode gerir kraftinn frá transistorinn sterkari til þess að geta notað DC motorinn og síðan þarf að nota viðnám á transistorinn til að minnka strauminn sem fer í gegnum hann bara eins og við gerum við venjulega LED peru.  

* [Tinkercad hönnun](https://www.tinkercad.com/things/8Xxbbnfpuzj-glorious-hango-inari)
* [Verkleg hönnun](https://github.com/SiggiMatti/Verkefni3-VESM2/blob/master/IMG_266170856.MOV)
* [Kóðaskrá](https://github.com/SiggiMatti/Verkefni3-VESM2/blob/master/dcmotor_mar23a/dcmotor_mar23a.ino)  

## Verkefni 3.3
* [Tinkercad hönnun](https://www.tinkercad.com/things/7ODbnUXFFjz-verkefni-33)
* [Verkleg hönnun](https://github.com/SiggiMatti/Verkefni3-VESM2/blob/master/IMG_0256.MOV)
* [Kóðaskrá](https://github.com/SiggiMatti/Verkefni3-VESM2/blob/master/l39a-dcmotor_mar26a.ino)

* Hvað er hægt að gera með L293D?  
L293D eykur struminn sem að er gefinn til hans sem að leyfir okkur meðal annars að nota DC motor án þess að eyðileggja neitt því að hann þarf háan straum til að geta virkað.  
* Hver er munurinn á L293 or L293D?  
L293D hefur H-brú og það gerir því kleift að skipta um átt mótorsins með því að nota fjóra takka og það fer eftir því hverjir tveir takkar eru opnir hvor áttina straumurinn fer í.  
* Í lesson 15 er eftirfarandi kóðabútur, útskýrðu hann útfrá H-Bridge  
Þessi kóðabútur tekur inn hraða mótorsins og stillir hraðann og tekur líka inn hvort það er búið að ýta á takkann eða ekki og snýr honum við eða ekki út frá því. Þetta virkar með því að nota digitalWrite(in1Pin, ! reverse) og digitalWrite(in2Pin, reverse) því að með því að nota upphrópunarmerki hjá in1Pin þá þýðir það not og er öfugt við það sem reverse er svo ef reverse er HIGH þá væri in1Pin LOW, en in2Pin notar ekki upphrópunarmerki svo að þessir tveir pinnar eru aldrei það sama og það þarf líka að vera þannig því að til þess að geta notað H-Bridge mega tveir pinnar aldrei vera báðir HIGH eða lOW því þá short circuitar það því þá er rafmagnið ekki að flæða rétt.  
* L293D er með tvo +V pinna (8 and 16), útskýrðu þá.  
Pinni 8 er notaður til að gefa straum til motorana sem eru tengdir og pinni 16 er notaður til þess að gefa straums til L293D chippinu sjálfu.
* Brushed DC motor  
Brushed DC motorar eru ódýrir mótorar sem að koma í mjög mörgum stærðum sem notar kopar hring til að snúa sér. Það er hægt að nota hann í t.d. leikföng því að hann er mjög ódýr og kemur í mörgum stærðum, það er líka hægt að nota hann í símum sem buzzer með þvi að nota mjög lítinn motor sem að er svakalega ódýrt.  
* Brushless DC motor  
Brushless DC motorar gefa miklu minna hljóð frá sér heldur en brushed DC motorar og eru miklu einfaldari en þeir. Því að þeir eru svo hljóðlátir er meðal annars hægt að nota þá í viftur, dróna og rafmagnsbíla.  
* Stepper motor  
Stepper motorar færast í litlum skrefum og eru þá með mjög góða staðsetninganákvæmni og hraðanákvæmni. Út af nákvæmni þeirra eru þeir oft notaðir í 3D printurum, róbotum og prenturum.
