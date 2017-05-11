# Ülessedmine kasutades Eclipse Neoni
## Projekti seadistamine
* Klooni giti repo https://github.com/reimovellemaa/Swedbank.git
* Impordi projektid enda arvutisse
* Paremklikk Dashboardil -> Run as -> Maven build... [Goali reale kirjutada: clean install] -> Run (Konsooli peab tulema "BUILD SUCCESS") (Dashboard/target kausta peab tekkima _Dashboard.war_)

## Serveri seadistamine
* Vajuta Window -> Show/View -> Servers
* Avanenud aknas paremklikk -> New -> Server
* Apache kaustast vali Tomcat v9.0 Server
* Vajuta Next ja _Tomcat installation directory_ kõrval vajuta Browse ja suuna tomcat9 kaustale.
* Vajuta Finish
* Paremklikk _Tomcat v9.0 Server_'il -> Add and Remove... -> Vali Dashboard -> Add -> Finish
* Vajuta _Start the server_ (Roheline play-nupp) (või shortcut Ctrl + Alt + R)

## Ava veebilehitseja ja mine aadressile http://localhost:8080/Dashboard


