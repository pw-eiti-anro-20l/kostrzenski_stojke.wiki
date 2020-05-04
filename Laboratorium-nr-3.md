# Dokumentacja laboratorium nr 3 ANRO
Celem laboratorium było rozwinięcie programu stworzonego na laboratorium nr 2 o 2 węzły (NON_KDL i KDL) rozwiązujące prostą kinematykę manipulatora.
Aby uruchomić program należy:
1. W terminalu w przestrzeni roboczej ROSa wywołać komendę `catkin_make`
2. Następnie ustawić źródło : `source ./devel/setup.bash`
3. Przejść do katalogu launch i uruchomić rviz oraz model komendą `roslaunch dynamic_lab3.launch`
4. Otworzyć drugi terminal w przestrzeni roboczej ROSa i ustawić w źródło jak w pkt. 2.
5. Uruchomić węzły komendą `roslaunch runboth.launch`

## non_kdl_dkin.py
Plik składa się na definicję klasy oraz jej inicjalizację. W konstruktorze `__init__(self)` następuje podstawowa konfiguracja węzła i załadowanie informacji na temat robota z plików JSON. Funkcja `check()` sprawdza poprawność przesłanych danych. Funkcja `publish_position_to_rviz(self, pose)` jest wywoływana w odpowiedzi na przesłanie wiadomości z tematu `/joint_states`. Tam na początku tworzona jest macierz transformacji jednorodnej i po kolei zmieniana dla każdego kolejnego członu według wzoru:

![](https://user-images.githubusercontent.com/18964478/80930423-c743e780-8db3-11ea-80c4-32ca15369ef1.png)

Na koniec wysyłana jest zmienna PoseStamped na podstawie wyliczonej macierzy.

## KDL.py
Plik składa się z 2 funkcji : `check()`, która odpowiada za sprawdzanie, czy pozycja robota mieści się w zadanych ograniczeniach oraz `kin_fwd()`, która jest odpowiedzialna za obsługę węzła KDL.

 Na początku programu wczytywane są pliki JSON z parametrami DH (**dh_parametres.json**) robota oraz ograniczeniami (**restrictions.json**). Następnie ( jeżeli funkcja `check()` nie wykryje błędu ) przeprowadzane są obliczenia prostej kinematyki za pomocą biblioteki PyKDL. Ostatecznie uzyskana pozycja węzła jest publikowana na temacie poprzez Publisher.

## Wykres
![](https://user-images.githubusercontent.com/18964478/80930453-f4909580-8db3-11ea-9697-6975c521baa1.png)

## Testy
Wystawiane wartości stawów zostały porównane z oryginalnym modelem robota. Obliczona końcówka została przedstawiona odpowiednio zwiększonym znacznikiem osi. Zmiana wysyłanej wiadomości powoduje poprawne przesuwanie znacznika:

![](https://user-images.githubusercontent.com/18964478/80930456-f8241c80-8db3-11ea-8639-4ddd723d551a.png)

![](https://user-images.githubusercontent.com/18964478/80930457-f8241c80-8db3-11ea-8650-fe0f5f6f230a.png)

Testy przeprowadzono także przy użyciu narzędzia `rqt_plot`. Przebiegi wyglądają następująco. Jak widać, korelacja przebiegów potwierdza poprawność implementacji:

![](https://user-images.githubusercontent.com/18964478/80956004-a190ff80-8e00-11ea-846b-64a936a0ce21.png)

![](https://user-images.githubusercontent.com/18964478/80955996-9e960f00-8e00-11ea-9315-74fec572b80f.png)

![](https://user-images.githubusercontent.com/18964478/80956003-a05fd280-8e00-11ea-9eef-84f9dc7969e3.png)

Testy ograniczeń przeprowadzono wymuszając mniejszy zakres ruchu w górę do 0.5. Wtedy wizualizacja w RVIZie pokazuje, że jeden znacznik został zablokowany na danej wysokości:

![](https://user-images.githubusercontent.com/18964478/80956226-182dfd00-8e01-11ea-9d8f-b56471a0bd78.png)

ograniczenie widać także na przebiegu gdzie około 75 sekundy `/geometry_msgs/pose/position/x` zostało ograniczone do danej wartości:
![](https://user-images.githubusercontent.com/18964478/80956003-a05fd280-8e00-11ea-9eef-84f9dc7969e3.png)
