Eine neue Firmware der go DMD Clock kann mit Hilfe eines USB Kabels und dem Programm avrdude vom PC aus geflashed werden.

Die Firmware liegt als HEX File vor und hier direkt bei GITHUB herunter geladen werden.

Windows Benutzer installieren am einfachsten WinAVR http://sourceforge.net/projects/winavr/files/WinAVR/20100110/ dort ist avrdude enthalten. Alternativ geht auch die ArduinoIDE.

Bei WinAVR findet sich avrdude im "bin" Verzeichnis von WinAVR also z.B. C:\WinAVR-20100110\bin\avrdude.exe

Bei der ArduinoIDE ist avrdude im Pfad hardware\tools\avr\bin versteckt.

Linux Nutzer finden sicherlich selbst heraus wie avrdude zu installieren ist.

Wenn man den Arduino mit einem USB Kabel mit dem Rechner verbindet, wird ein neuer COM Port / ein neues Device erstellt. Unter Windows z.B. COM7 unter Linux z.B. /dev/ttyACM0.

Das Flashen der Firmware erledigt dann der Aufruf:

`avrdude -p m2560 -c stk500v2 -P <COM-Port> -b 115200 -F -U flash:w:go-dmd-firmware-v1.0.hex`

also unter Windows mit COM7:

`avrdude -p m2560 -c stk500v2 -P \\.\com7 -b 115200 -F -U flash:w:go-dmd-firmware-v1.0.hex`

Welchen COM-Port sich der Arduino "nimmt" ist je nach Rechner unterschiedlich, weil ja schon andere Geräte an den PC anschlossen sein könnten. Man muss also zuvor in der Systemsteuerung schauen, welcher COM-PORT zum Arduino gehört.
