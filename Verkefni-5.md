# Verksmiðja verkefni 5
Jökull Smári Gestsson

### 5.1 Mótorar og hreyfingar
1. Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC motor
Stýrimótorar eru svipaðir og DC mótorar en eru bara með innbygð stjórnborð sem fær merki frá örstýrningus. Flestir servó mótorar hafa takmarkaðan snúning
2. Hvernig er hægt að stjórna í hvora áttina DC motor snýst án kóða
Það er hægt að stjórna í hvora áttina DC mótotinn snýst með því að snúa batterýið við eða skifta vírana við refsegglingum.

### 5.2 Servo mótors
1. Settu upp og keyrðu sweep kóðann á brauðbretti. 
[video.....](https://github.com/JokullS/VESM1VS-V21-1/blob/e82ef334424cb31a44e4a15a212fa79cd2c24f72/IMG-5544.MOV)
https://lastminuteengineers.com/servo-motor-arduino-tutorial/#arduino-code-sweep
Búðu til youtube channel sem heitir Jölli tæknó snillinn.
2. Settu upp og keyrðu Knob kóðann á brauðbretti.
https://lastminuteengineers.com/servo-motor-arduino-tutorial/#controlling-servo-with-a-potentiometerg g
Ég reyndi að gera þetta án þess að nota batterí, en arduinoið mitt hittnaði alveg svakalega mikið af því. þannig ég þori eginlega ekki að reyna aftur. :(
[video 2 (virkar ekki)](https://github.com/JokullS/VESM1VS-V21-1/blob/96bb898eda251aa8f3571b29722b20a46420716c/IMG-5586(1).MOV)
### 5.3 Rafþéttar (e. capasitor)
1. Hver er munurinn á rafhlöðu og rafþétti?
Rafhlaða: getur skilað miklu meiri orku í lengri tæima en rafþétti
Rafþéttir: er með miklu minni geymslu en rafhlaða en getur samt losað meiri orku hraðar en raflaða (ef þig vantar mikkla orku hratt)
2. Hver er munurinn á Nonpolarized (NPD) og polarized (PD) þéttum?
Polarized (PD): er með jákvæða leiðslu(lead) sem þarf að tengja við rafmagn og neikvæða leiðslu(lead) sem þarf að tengjast ground
Nonpolarized (NPD): geta verið tengdir á hvaða hátt sem er
3.Afhverju er heppilegt að nota rafþéttir með mótor?
?
### 5.4 skrefamótorar (e. stepper motors)
Force*s (vegalengd)
Er ekki með tölvukubbin sem vantar í þessu.
### 5.5 
Stall current (amp): magn af straum sem mótor dregur þegar hann stöðvast
Free current (amp): magn straumsins þegar mótor dregur þegar hann er án álags
### 5.6 
Brushed DC Motor 6V, 11500 rpm
https://www.robotshop.com/en/brushed-dc-motor-6v-11500rpm.html

•	Á hvaða spennusviði vinnur hann? 3 – 12V
•	Hver er hámarkssnúnungshraði RPM (m.v 6V)? 11,500rpm
•	Hver er lausagangs straumur (free run current) við 6V? 70 mA
•	Hver er hámarksstraumur (stall current) við 6V? 800 mA
•	Hver er þvermál öxuls? 2 mm

### 5.7 
Torque= er snúningskraftur. 
T.d ef torque er að snúa einhvern hlut mun hluturinn búa til kraft við brún hans.
### 5.8
Svar = 0.5 * 9.5 = 4.75
### 5.9
Svar = 3 línur * 5kg = 15kg
### 5.10 
Svar = 1 * 9.0 = 9
Svar = 1000 / 4 tannhjól = 250
### 5.11 
Svar: Línuritið sýnir okkur að straumur og torque eru í réttu hluttfalli
Meiri torque þýðir meiri straumdráttur en straumur og snúningshraði er öfugur.
Því hraðar sem mótorinn snýst, því minni er staumurinn.

