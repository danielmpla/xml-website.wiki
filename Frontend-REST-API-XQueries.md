Übersichtsseite für die Frontend-REST-API XQueries

### Inhalt
* User
* Device
* Zone

### XQueries für den User
#### createUser
URL: exist/positiontrack/createUser  
Methode: POST  
Request-Body: `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user></data>`  
Doc: Der XQuery überprüft ob der im Request-Body übergebene Nutzername schon vergeben ist oder nicht. Ist der Nutzername noch nicht vergeben, wird ein neuer Nutzer mit diesem Namen und dem übergebenen Password erzeugt und in die Datenbank eingetragen. Der XQuery liefert in diesem Fall ein `true` und den HTTP-Statuscode 201 für Created zurück. Im Fehlerfall er hingegen `false` und den HTTP-Statuscode 400 (Bad Request) falls der Nutzer bereits existiert oder 403 (Forbidden) falls der Datenbank-Login fehlschlägt. Wird der XQuery mit einer nicht zulässigen Methode auf gerufen, wird der HTTP-Statuscode 405 (Method Not Allowed) mit den erlaubten Methoden zurückgegeben.

#### updateUser
URL: exist/positiontrack/updateUser  
Methode: POST  
Request-Body: `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><update>*Tags die geupdatet werden sollen (<username/> oder <userpassword/>)*</update></data>`  
Doc: Der XQuery überprüft ob der Nutzer dessen Nutzerdaten übergeben wurden zu der Änderung berechtigt ist. Ist dies der Fall werden die im `<update>`-Tag angegebenen Wert des Nutzers ersetzt. Soll der Name des Nutzer geändert werden wird zu vor überprüft ob der neue Name schon vergeben ist, andernfalls kommt ein Fehler zurück. Konnten die Änderungen durchgeführt werden liefert der XQuery ein `true` und den HTTP-Statuscode 200 (Ok) zurück. Im Fehlerfall liefet er hingegen `false` und den HTTP-Statuscode 400 (Bad Request) falls die Änderung nicht durchgeführt werden konnte oder 403 (Forbidden) falls der Datenbank-Login fehlschlägt. Wird der XQuery mit einer nicht zulässigen Methode auf gerufen, wird der HTTP-Statuscode 405 (Method Not Allowed) mit den erlaubten Methoden zurückgegeben.

#### login
URL: exist/positiontrack/login  
Methode: POST  
Request-Body: `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user></data>`  
Doc:

### XQueries für die Devices
#### createDevice
URL: exist/positiontrack/createDevice  
Methode: POST  
Request-Body: `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><device><clientMac>MAC</clientMac><name>DEVICENAME</name><color>COLOR</color></device></data>`  
Doc:

#### updateDevice
URL: exist/positiontrack/updateDevice  
Methode: POST  
Request-Body: `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><device><clientMac>MAC</clientMac></device><update>*Tags die geupdatet werden sollen (<name/> oder <color/>)*</update></data>`  
Doc:

#### deleteDevice
URL: exist/positiontrack/deleteDevice  
Methode: POST  
Request-Body: `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><device><clientMac>MAC</clientMac></device></data>`  
Doc:

### XQueries für die Zones
#### createZone
URL: exist/positiontrack/createZone  
Methode: POST  
Request-Body: `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><device><clientMac>MAC</clientMac></device><zone><name>ZONENAME</name><restricted>BOOLEAN</restricted><longitude>FLOAT</longitude><latitude>FLOAT</latitude><radius>FLOAT</radius></zone></data>`  
Doc:

#### updateZone
URL: exist/positiontrack/updateZone
Methode: POST  
Request-Body: `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><device><clientMac>MAC</clientMac></device><zone><name>ZONENAME</name></zone><update>*Tags die geupdatet werden sollen (<name/>, <restricted/>, <longitude/>, <latitude/> und <radius/>)*</update></data>`  
Doc:

#### deleteZone
URL: exist/positiontrack/deleteZone  
Methode: POST  
Request-Body: `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><device><clientMac>MAC</clientMac></device><zone><name>ZONENAME</name></zone></data>`  
Doc:
