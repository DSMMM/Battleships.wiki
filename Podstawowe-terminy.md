# Nasze serwery
* Pracujemy na dwóch osobnych serwerach wirtualnych OVH. Oba mają 2 GB RAM i 20 GB przestrzeni dyskowej. Na obu jest zainstalowane Ubuntu (18.4 na tym z Jenkinsem, 16.4 na produkcyjnym).
* Pierwszy serwer: na nim jest postawiony Jenkins do ciągłej integracji projektu.
* Drugi serwer: na nim jest działający (oby) serwer aplikacji, wgrywany za pomocą Jenkinsa. Zainstalowany tam jest też Tomcat (po co?).
* Jak są zabezpieczone serwery? - Tomek ma o to pytać
# Jenkins
Program do ciągłej integracji. Organizuje walidację i instalację na serwerze nowych wersji rozwijanego oprogramowania.
# Tomcat
# JavaFX