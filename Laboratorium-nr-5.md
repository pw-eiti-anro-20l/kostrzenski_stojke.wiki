# Dokumentacja na laboratorium nr 5
Aby uruchomić program należy:

1. W terminalu w katalogu lab_5 ustawić pliki na wykonywalne:
`chmod +x ocmd.py`
`chmod +x ocmd_rect.py`
2. W kolejnym terminalu w katalogu catkin_ws ustawić źródło: `source devel/setup.bash`
3. Wykonać komendę `roslaunch lab_5 circle.launch` bądż `roslaunch lab_5 rectangle.launch` (w zależności od rodzaju trajektorii).
4. Uruchomić algorytm odwrotnej kinematyki w kolejnym terminalu: `rosrun lab_5 inv_kin.py`
5. Wrócić do terminala z punktu 1. i włączyć odpowiednią trajektorię:
`rosrun lab_5 ocmd.py`
lub
`rosrun lab_5 ocmd_rect.py`
## inv_kin.py
### Opis
Plik składa się na prostą inicjalizację węzła ROS a następnie zaczęcie nasłuchu na temat `/oint`. Funkcja 'handle_inversion' zajmuje się zagadnieniem odwróconej kinematyki dla zadanego manipulatora. Na początku wyjmuję zadane współrzędne końcówki. Potem sprawdzam czy zadane współrzędne mieszczą się w możliwym zasięgu działania manipulatora. Dalej buduję odpowiedni obiekt typu `JointState`, tam obliczam pozycję każdego stawu. Robot jest zbudowany w taki sposób, że zadanie odwróconej kinematyki jest względnie proste. We wzorze należy tylko uwzględnić długości członów manipulatora oraz odwrócenie jednego członu względem układu współrzędnych.

## ocmd.py
### Opis
Plik składa się z klasy `circle()`, która cyklicznie propaguje ruch po elipsie, uwzględniając ruch robota. Wewnątrz klasy ustawione jest oczekiwanie na serwis sterujący pozycją robota, aby ruch po elipsie był powiązany z ruchem końcówki.
## ocmd_rect.py
### Opis
Program jest analogiczny do tego w pliku `ocmd.py`, tylko ruch przebiega po prostokącie. Jego ruch odbywa się zgodnie z daną regułą: najpierw wykonuje się ruch po osi x do momentu osiągnięcia wartości granicznej, a następnie tak samo porusza się końcówka po osiach y oraz z jednocześnie.
## Wykres
![graf](https://user-images.githubusercontent.com/18964478/83366047-d31fcb00-a3ac-11ea-9715-70082fc570e5.png)  
## Struktura systemu
Usługa `ocmd` lub `ocmd_rect` wysyła wywołanie do `oint`, gdzie publikowana pozycja jest publikowana na temacie w RVIZ oraz do obliczeń odwrotnej kinematyki. Następnie `ikin` (odwrotna kinematyka) publikuje pozycję na `robot_state_publisher`. Ostatecznie stamtąd otrzymana konfiguracja jest publikowana w RVIZ.


## Testy
Testy przeprowadzono wywołując dla manipulatora kolejne przykładowe trajektorie. W przedstawionych poniżej przypadkach są to elipsa oraz kwadrat. Jak można zauważyć, wszystkie pozycje są cykliczne interpolowane. Dla elipsy pojedyncze pozycje są widoczne jako sinusoidy, dla kwadratu są to linie proste. Dodatkowo, pomiędzy przejściami między interpolacjami widać płynne przejście. Najpierw manipulator doprowadzany jest do pozycji początkowej, a potem dopiero sterowany według algorytmu. Zapobiega to skokowym zmianom pozycji, które są fizycznie niemożliwe do zrealizowania.<br>

Punkty **(2)** i **(5)** na wykresie przedstawiają płynne przejście między trajektorią kwadratu, a trajektorią elipsy.

Punkty **(4)** i **(6)** na wykresie przedstawiają płynne przejście między trajektorią elipsy, a kwadratu.

Pewnym zjawiskiem widocznym na wykresach są dziwne zakłócenia oznaczone jako punkty **(1)** i **(3)**. Wynikają one z niepoprawnego działania `rqt_plot`. Przy dużym obciążeniu komputera występują właśnie tego rodzaju zakłócenia. Nie przedstawiają one rzeczywistego ruchu manipulatora, tylko błędy w działaniu narzędzia mierzącego.

![ros1](https://user-images.githubusercontent.com/18964478/83366015-a7044a00-a3ac-11ea-9d6d-d84571956644.png)
![ros2](https://user-images.githubusercontent.com/18964478/83395569-d5a91180-a3fa-11ea-9790-4e83b019419b.png)
![ros3](https://user-images.githubusercontent.com/18964478/83395571-d641a800-a3fa-11ea-949a-f3cb3b8b563b.png)
### <br>Dla tematu `oint` (oś x - czas, oś y - pozycja w układzie współrzędnych):
Wykres 1. Ruch po prostokącie na temacie `oint`
![plot1](https://user-images.githubusercontent.com/18964478/83366030-b5526600-a3ac-11ea-9a1c-4c8eea97a9e9.png)
Wykres 2. Zmiana ruchu po prostokącie na ruch po elipsie
![w1](https://user-images.githubusercontent.com/18964478/83395574-d6da3e80-a3fa-11ea-8185-11f8cd5120d2.png)
Wykres 3. Ruch po elipsie na temacie `oint`
![w2](https://user-images.githubusercontent.com/18964478/83395578-d772d500-a3fa-11ea-9cf3-8a42c93c50db.png)
### <br>Dla tematu `joint_states` (oś x - czas, oś y - względna pozycja członów robota):
Wykres 4. Ruch po prostokącie na temacie `joint_states`
![p1](https://user-images.githubusercontent.com/18964478/83366236-fc8d2680-a3ad-11ea-81b2-c33224e146a3.png)
Wykres 5. Zmiana ruchu po prostokącie na ruch po elipsie
![w3](https://user-images.githubusercontent.com/18964478/83395580-d772d500-a3fa-11ea-8e69-66741045ae8d.png)
Wykres 6. Ruch po elipsie na temacie `joint_states`
![w4](https://user-images.githubusercontent.com/18964478/83395581-d80b6b80-a3fa-11ea-88fb-04e3bd712b9c.png)