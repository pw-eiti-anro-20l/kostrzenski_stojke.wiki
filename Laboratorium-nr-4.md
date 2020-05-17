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