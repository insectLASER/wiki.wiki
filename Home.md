### Cel

Autonomiczne działko laserowe zdolne do eksterminacji małych owadów biegających.

### Zarys

Działko ma znajdować się na podwyższeniu względem podłogi (40-90 cm) i kierować promień lasera na rozpoznane obiekty. Do rozpoznawania obiektów ma być wykorzystany OpenCV, a kierowanie promieniem lasera ma być możliwe dzięki modułom galvo (lustrom umieszczonym na galwanometrach). Oczekiwane pokrycie powierzchni przez rozpoznawanie obrazu i promień lasera to 400-1600 cm<sup>2</sup>. Urządzenie będzie posiadało zabezpieczenia oparte o czujki ruchu PIR, które wyłączą zasilanie lasera, jeśli wykryją w pomieszczeniu obecność ludzi lub zwierząt. 

### Problematyka

Główne zagadnienia projektu to komputerowe widzenie, kierowanie wiązką lasera i biologia owadów - obiektów.

#### Obiekty

Za obiekt testowy wybrano zwinnie poruszającego się rybika cukrowego, który osiąga rozmiary do 3x19 mm. Rybik prowadzi nocny tryb życia i unika światła. Do zbadania widzenie rybika w dalekiej czerwieni, być może nie reaguje na światło podczerwone.

#### Widzenie

Rozpoznawanie obiektów wymaga zastosowania w miarę szybkiej kamery, najlepiej z dużą rozdzielczością. Do zbadania wybrano kamery:
  * Creative Live! Cam Sync HD 720p,
  * OV5640 Banana Camera,
  * PlayStation Eye (PS3)

Samo rozpoznawanie zostanie zrealizowane na OpenCV, przy czym należy wziąć pod uwagę ograniczone możliwości CPU Banana Pi.

#### Strzelanie

Źródłem światła w prototypie będzie laser 500 mW z soczewką, którego promień będzie sterowany przez moduł galvo wyposażony w regulator. Opracowania wymaga szybki interfejs Banana Pi - moduł galvo.

#### Bezpieczeństwo

Czujka ruchu PIR powinna wyłączyć zasilanie lasera w przypadku wykrycia ruchu. Zabezpieczenie musi być sprzętowe, aby zadziałało w przypadku błędów w oprogramowaniu. Urządzenie będzie posiadało awaryjny wyłącznik "grzybkowy".