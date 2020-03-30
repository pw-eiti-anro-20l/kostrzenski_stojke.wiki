# Dokumentacja projektu na laboratorium nr 1 z przedmiotu ANRO
Celem projektu było skonfigurowanie oprogramowania ROS i stworzenie programu do sterowania żółwiem.

Po przeprowadzeniu procesu konfiguracji zgodnie z przewodnikiem ROS stworzono program, który znajduje się w tym repozytorium. Służy on do sterowania żółwiem, jednak powinien zapewnić sterowanie poprzez użycie innych klawiszy niż w przewodniku.

Aby uruchomić program należy:
1. W terminalu w przestrzeni roboczej ROSa wywołać komendę `catkin_make`
2. Następnie ustawić źródło : `source ./devel/setup.bash`
3. Włączyć drugi terminal i w nim włączyć roscore komendą `roscore `
4. Uruchomić program w pierwszym terminalu komendą `roslaunch lab_1 turtlekeyboard.launch`.

Jeżeli wystąpi błąd ’no module found pynput.Keyboard’ należy ściągnąć bibliotekę komendą `pip install pynput` 

## Pliki źródłowe
###  turtle_keyboard_kontroller.py

Program składa się z 1 pliku źródłowego turtle_keyboard_kontroller.py, gdzie na początku za pomocą klasy `Listener` wykonuje się czytanie klawiszy z serwera parametrów znajdującym się w roslaunch i one będą służyły do sterowania. Jeżeli coś na tym etapie się nie powiedzie, program uzupełni listę klawiszy o odpowiedni z domyślnych : 'w','s','a' lub 'd'. Po przypisaniu odpowiednich wartości klawiszom, program czyta, jaki klawisz został wciśnięty na klawiaturze i jeśli jest jednym z klawiszy sterujących, odpowiednio porusza żółwiem. Ponadto użyto klasy Publisher, która systematycznie publikuje informacje na temat aktualnej prędkości żółwia.
Plik składa się z 4 funkcji:
* * `__init__(self)` : 
Inicjalizuje ona węzeł odpowiedzialny za sterowanie żółwiem, tworzy obiekt klasy `Publisher` do tworzenia wiadomości o położeniu żółwia oraz pobiera dane z serwera parametrów wywołując funkcję `get_turtle_controls()`
* * `start(self)` :
Tworzy obiekt klasy `Listener` do pobierania informacji o wciśnięciu klawiszy na klawiaturze (
`self.keyboard_listener = Listener(on_press=self.key_pressed)` )
* * `get_turtle_controls(self)` : ta funkcja pobiera dane z serwera parametrów i weryfikuje, czy wszystkie parametry z serwera są poprawnie zdefiniowane i jeśli brakuje pewnego parametru, przypisany zostaje jeden z domyślnych przycisków.

* * `key_pressed(self,key)` : Sprawdza, czy został wciśnięty przycisk na klawiaturze i weryfikuje, czy nie jest jednym z klawiszy sterujących. Jeżeli nastąpiło wciśnięcie przycisku odpowiedzialnego za sterowanie, następuje ruch żółwia oraz wysłanie wiadomości przez Publishera.

### turtlekeyboard.launch
Ten plik znajdujący się w katalogu _launch_ tworzy 2 węzły : "sim" odpowiedzialny za wyświetlanie żółwia w symulatorze oraz "controller", w którym zawarty jest serwer parametrów wymaganych do sterowania żółwiem.

## Schemat struktury systemu
Przez temat `/turtle1/cmd_vel` od węzła `/controller` do węzła `/sim` jest przesyłana wiadomość typu `Twist`.
![rosgraph](https://user-images.githubusercontent.com/56699026/77896674-ef9e6a80-7278-11ea-806f-c42841c3aaa0.png)
