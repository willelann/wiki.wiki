 
d-dir rwx-u(7) rwx-g (5)rwx-a 
read user
write group
executable all
0-7 
chmod UGA filnamn
chown U:G filnamn



   1  touch
    2  mkdir lektion
    3  cd lektion
    4  sudo mkdr root
    5  sudo mkdir root
    6  cd root
    7  touch test
    8  sudo touch test
    9  cd ..
   10  mkdir rights
   11  touch test
   12  cd rights/
   13  chmod 777 test
   14  touch test
   15  ./test
   16  cd rights/
   17  touch test
   18  chmod 555 test
   19  ./tesst
   20  ./test
   21  chmod 643 test
   22  touch testa
   23  chown 210 test
   24  chown 210 testa
   25  cd..
   26  sudo chown root:root rights
   27  rm-rf lektion/
   28  sudo rm-rf lektion/
   29  history