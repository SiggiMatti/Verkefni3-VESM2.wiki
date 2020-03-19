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
D0 - D7 eru data pinnar sem við notum til að senda upplýsingar til lcd skjásins, RW notum við til að skrifa eða lesa, EN pinnan notum við til þess að segja lcd-inu hvenær upplýsingarnar eru tilbúnar til að verða lesnar, RS pinnan notum við til þess að velja hvort við viljum skrifa á skjáinn stafi eða hvort við viljum senda upplýsingar á skjáinn eins og að cleara hann, VO til að stjórna contrastinu og A og K pinnanrir stjórna bakljósinu. Það þarf að stýra LCD1602 með nokkrum pinnum því að skjárinn virkar bara ekki án þeirra. Til að stjórna lcd-inu þarftu að tengja EN, RS og RW vilt alltaf hafa þá tengda því að skjárinn fær að vita hvað hann á að gera með þeim og pinnarnir D0 - D7 senda upplýsingar um hvaða stafi þú vilt byrta á skjáinn svo þú þarft að nota nokkra pinna því að annars bara fær lcd skjárinn ekki nóg af hlutum sem að lætur hann virka.  
* [Tinkercad hönnun](https://www.tinkercad.com/things/5ctg9kI1CYu-verkefni-31)
* [Verkleg hönnun]()

