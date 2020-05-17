# Dokumentacja z laboratorium nr 4 na przedmiot ANRO
Aby uruchomić program należy:
1. W terminalu w katalogu lab_4 ustawić pliki na wykonywalne: <br>
`chmod +x jint.py` <br>
`chmod +x oint.py`
2. W kolejnym terminalu w katalogu catkin_ws ustawić źródło: `source ./devel/setup.bash`
3. Wykonać komendę `roslaunch lab_4 jint.launch`.
4. Wrócić do terminala z punktu 1. i włączyć jeden z interpolatorów: <br>
`rosrun lab_4 jint.py`<br>
lub <br> 
`rosrun lab_4 oint.py`

## oint.py
### Opis
lik składa się na definicję klasy oraz jej inicjalizację. W konstruktorze `__init__(self)` następuje podstawowa konfiguracja węzła czyli:
* inicjalizacja początkowych wartości pozycji, orientacji układu
* określenie częstotliwości obliczania kolejnych kroków interpolacji
* inicjalizacja węzła
* inicjalizacja obiektów typu `Publisher`
* inicjalizacja serwisu

Funkcja `validate_message()` sprawdza poprawność zapytania wykonanego do serwisu. Funkcja `create_interpolation(self, data)` jest wywoływana w odpowiedzi na wykonanie zapytania do serwisu. W niej następuje kolejne obliczanie kroków interpolacji liniowej układu oraz wysłanie ich na odpowiedni temat do RVIZa. Dodatkowo wykreślamy pokonaną przez układ ścieżkę.

### Wykres
![lab4_wykres](https://user-images.githubusercontent.com/18964478/82158926-35e07500-988b-11ea-80d5-67f2c9e75f49.png)

### Testy
Testy przeprowadzono wywołując serwis dla kilku różnych pozycji według instrukcji:
`rosservice call /oint_srv_control -- <x> <y> <z> <qx> <qy> <qz> <qw> <t>`
Wartości poszczególnych współrzędnych widać na poniższym przebiegu. Dodatkowo została zamieszczona przez układ ścieżka w środowisku RVIZ:

![lab4_plot](https://user-images.githubusercontent.com/18964478/82158965-8788ff80-988b-11ea-9b1a-0e4c7030edec.png)
![lab4](https://user-images.githubusercontent.com/18964478/82158966-88ba2c80-988b-11ea-9213-cfb93eb0d34d.png)