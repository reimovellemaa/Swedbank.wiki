## Kui pole Dashboard.war faili, mida serveris käima panna:
* Klooni giti repo https://github.com/reimovellemaa/Swedbank.git Eclipse Neon-iga
* Impordi projektid enda arvutisse
* Paremklikk Dashboardil -> Run as -> Maven build... [Goali reale kirjutada: clean install] -> Run (Konsooli peab tulema "BUILD SUCCESS") (Dashboard/target kausta peab tekkima _Dashboard.war_)

# Kui Dashboard.war fail on olemas:
* Ava FileZilla ja logi sisse - server: ec2-52-56-213-74.eu-west-2.***.***.*** kasutajanimi: ****** parool: *****
* Tõsta Dashboard.war /opt/tomcat9/webapps kausta (asub eclipses _Dasboardi_ projekti _target_ kaustas)
* Tee tomcatile restart - (`sudo su` ja `./opt/tomcat9/bin/catalina.sh stop` ning `./opt/tomcat9/bin/catalina.sh start`)
