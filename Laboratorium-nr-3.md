# Dokumentacja laboratorium nr 3 ANRO
Celem laboratorium było rozwinięcie programu stworzonego na laboratorium nr 2 o 2 węzły (NON_KDL i KDL) rozwiązujące prostą kinematykę manipulatora.
Aby uruchomić program należy:
1. W terminalu w przestrzeni roboczej ROSa wywołać komendę `catkin_make`
2. Następnie ustawić źródło : `source ./devel/setup.bash`
3. Przejść do katalogu launch i uruchomić rviz oraz model komendą `roslaunch dynamic_lab3.launch`
4. Otworzyć drugi terminal w przestrzeni roboczej ROSa i ustawić w źródło jak w pkt. 2.
5. Uruchomić węzły komendą `roslaunch runboth.launch`
## KDL.py
Plik składa się z 2 funkcji : `check()`, która odpowiada za sprawdzanie, czy pozycja robota mieści się w zadanych ograniczeniach oraz `kin_fwd()`, która jest odpowidzialna za obsługę węzła KDL.

 Na początku programu wczytywane są pliki JSON z parametrami DH (**dh_parametres.json**) robota oraz ograniczeniami (**restrictions.json**). Następnie ( jeżeli funkcja `check()` nie wykryje błędu ) przeprowadzane są obliczenia prostej kinematyki za pomocą biblioteki PyKDL. Ostatecznie uzyskana pozycja węzła jest publikowana na temacie poprzez Publisher.
