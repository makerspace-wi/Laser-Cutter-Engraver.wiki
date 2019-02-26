Die Leistung des Lasers wird über ein PWM-Signal eingestellt.
Dabei handelt es sich um Rechteckimpulse mit 5 Volt gegen Masse und einer Frequenz von ca. 1kHz.

Über LightBurn wurden unterschiedliche Leistungen vorgegeben und die Impulsdauer gemessen:

| Leistungsvorgabe | Impulsdauer                  | 
| :--------------: | ---------------------------: | 
| 100 %            | 1000 &micro;s  (Dauerstrich) | 
| 50 %             | 500 &micro;s                 |
| 10 %             | 100 &micro;s                 |
| 5 %              | 56 &micro;s                  |
| 2 %              | 28 &micro;s                  |
| 1 %              | 16 &micro;s                  |
| 0.1 %            | 8 &micro;s                   |
| 0.01 %           | 8 &micro;s                   |

<img src="https://github.com/makerspace-wi/Laser-Cutter-Engraver/blob/master/doc/components/PwmSignal10Prozent.jpg" />  
    
In der Controllerbox wird das PWM-Signal über eine kleine Platine geführt.  
Blau und weiß : Masse  
Grün/gelb und grün: Signal  
Von Signal zu Masse ein 1k&Omega; Widerstand  

<img src="https://github.com/makerspace-wi/Laser-Cutter-Engraver/blob/master/doc/components/PwmPlatine.jpg" />