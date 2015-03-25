# Virtueller Roboter | Aufgabenstellung
Prof. G. Stark, Prof. Dr. P. Rosch, Marz 2015
## 1 Ziel
Das Modell eines Roboters wird stereoskopisch dargestellt und kann uber Gesten des Benutzers
gesteuert werden. So kann zum Beispiel ein Werkzeug der Hand des Benutzers
folgen oder die Bewegung des Roboters durch eine Geste unterbrochen werden.
## 2 Werkzeuge
Es stehen eine Reihe von Werkzeugen zur Verfugung, die fur die Losung der Aufgabe
eingesetzt werden konnen.
### 2.1 Zur Verfugung stehende Software
* **Sunrise-Workbench:** Entwicklungsumgebung fur die neue KUKA Roboter-Steuerung
Sunrise (Webseite).
* **SunSim:** Komponentenbasierter Robotersimulator, der auf der eigenen Robotersteuerungssoftware
MRobot basiert. Die Grundlagen sind im Buch Robotik mit MATLAB beschrieben.
Dieses Buch ist auch online verfugbar. Die Software ist im Labor M3.02
installiert, weitere Unterlagen nden Sie hier.
* **WorldViz Vizard:** Bibliothek zur interaktiven Darstellung virtuellerWelten mit Python-
Schnittstelle und IDE (Homepage).
* **FAAST:** Schnittstelle zum Kinect-Controller mit der Moglichkeit, Gesten zu denieren
(Homepage). Die Software stellt einen VRPN-Server zur Verfugung.
* **PPT Studio:** Software zur Kalibration und Ansteuerung des optischen Tracking-Systems
PPT X4. Ein Zugri auf die Marker-Positionen uber VRPN ist moglich.
### 2.2 Zur Verfugung stehende Hardware
* **Projektionssystem:** Das Raum M2.01 vorhandene System erlaubt die interaktive stereoskopische
Ausgabe von Inhalten auf einer 32 m groen Projektions
ache (Pressemitteilung).
* **Optisches Trackingsystem PPT X4:** Mit vier Kameras werden aktive Marker im Raum
detektiert. Die Software PPT-Studio berechnet die Positionen der Marker mit hoher
Genauigkeit (Webseite).
* **Microsoft Kinect:** Oberhalb der Projektions
ache ist ein Kinect-Sensor (
"
Kinect for
Windows\, siehe Wikipedia) installiert, der z.B. mit FAAST ausgelesen werden kann.