# **.war failid lähevad /opt/tomcat9/webapps/    kausta!**


# Failide lisamine serverisse:

## ESIMENE MOODUS:
Kloonid git repo https://github.com/reimovellemaa/Swedbank.git oma editori

## TEINE MOODUS:
1. Lood arvutis kausta, kus swedbank.sidron.ee sisu hakkad hoidma. (ntks "Swedbank")
2. Lähed sinna kausta, mis sa just lõid, paremklikk-> GIT Bash here
3. Teed selle oma local repoks `git init`
4. Kopeerid remote repo sisu `git clone https://github.com/reimovellemaa/Swedbank.git` oma masinasse
5. Lood/muudad faile seal kaustas
6. Muudatused valmis, siis `git add MUUDETUD_FAILI_NIMI`
7. Commitid muudatused, koos sõnumiga, kus kirjeldad, mida muutsid `git commit -m "KIRJELDUS"`
8. Pushid serverisse `git push origin master`