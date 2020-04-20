# Laboratorium nr 2 z przedmiotu ANRO
Celem laboratorium było napisanie pakietu w którym zwizualizujemy robota o zadanych parametrach w notacji Denavita-Hartenberga poprzez plik URDF.

Aby uruchomić program należy:
1. W terminalu w przestrzeni roboczej ROSa wywołać komendę `catkin_make`
2. Następnie ustawić źródło : `source ./devel/setup.bash`
3. Włączyć drugi terminal i w nim włączyć roscore komendą `roscore`
4. Uruchomić program w pierwszym terminalu komendą `roslaunch lab_2 static.launch` dla modelu statycznego lub `roslaunch lab_2 dynamic.launch` dla modelu dynamicznego/

## dh_converter.py
Plik składa się z jednej funkcji `dh_to_urdf()` która na podstawie parametrów notacji Denavita-Hartenberga tworzy plik URDF. Na początku z katalogu roboczego czytamy plik typu JSON z parametrami notacji. 

Każdy wiersz oznacza nowy człon robota. Stąd dla każdego są wykonywane odpowiednie obliczenia według zadanych osi obrotu i parametrów `a` i `d`. 

Na koniec zapisujemy plik `urdf.yaml` ze stworzonym plikiem URDF.

## Schemat struktury systemu
Przez temat `/joint_states` od węzła `/joint_state_publisher` do węzła `/robot_state_publisher jest przesyłana wiadomość typu `JointState`.

![rqt](https://user-images.githubusercontent.com/18964478/79703436-1f56f600-82ac-11ea-98b7-a28bb375fa76.png)

## Schemat manipulatora
Schemat manipulatora znajduje się w pliku `urdf.yaml`.

## Przebieg testów
Testy polegały na uruchomieniu środowiska RVIZ wraz z modelem robota oraz sprawdzeniu wizualizacji modelu.
Z pomocą narzędzia umożliwiającego poruszanie konstrukcją manipulatora sprawdzamy ruch modelu.

![rviz](https://user-images.githubusercontent.com/18964478/79703866-bd4bc000-82ae-11ea-8a48-42f367cf1264.png)

Wysyłanie wiadomości przez temat jest sprawdzane przez narzędzie `rqt_plot` tak jak na rysunku poniżej:
![plot](https://user-images.githubusercontent.com/18964478/79704229-bc1b9280-82b0-11ea-9c0c-e2acd8c19cef.png)


