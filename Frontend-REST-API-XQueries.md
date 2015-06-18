Übersichtsseite für die Frontend-REST-API XQueries

### Inhalt
* [[User|Frontend REST API XQueries#XQueries für den User]]
* [[Device|Frontend REST API XQueries#XQueries für die Devices]]
* [[Zone|Frontend REST API XQueries#XQueries für die Zones]]

### XQueries für den User
#### createUser
**URL:** exist/positiontrack/createUser  
**Methode:** POST  
**Request-Body:** `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user></data>`  
**Doc:** Das XQuery überprüft ob der im Request-Body übergebene Nutzername schon vergeben ist oder nicht. Ist der Nutzername noch nicht vergeben, wird ein neuer Nutzer mit diesem Namen und dem übergebenen Password erzeugt und in die Datenbank eingetragen. Das XQuery liefert in diesem Fall ein `true` und den HTTP-Statuscode 201 für Created zurück. Im Fehlerfall es hingegen `false` und den HTTP-Statuscode 400 (Bad Request) falls der Nutzer bereits existiert oder 403 (Forbidden) falls der Datenbank-Login fehlschlägt. Wird das XQuery mit einer nicht zulässigen Methode auf gerufen, wird der HTTP-Statuscode 405 (Method Not Allowed) mit den erlaubten Methoden zurückgegeben.

#### updateUser
**URL:** exist/positiontrack/updateUser  
**Methode:** POST  
**Request-Body:**`<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><update>*Tags die geupdatet werden sollen (<username/> oder <userpassword/>)*</update></data>`  
**Doc:** Das XQuery überprüft zu erst ob es einen Nutzer mit dem übergebenen Nutzernamen gibt und wenn dies der Fall ist weiterhin ob das Passwort dieses Nutzers mit dem übergebenen Passwort übereinstimmt. Ist dies der Fall werden die im `<update>`-Tag angegebenen Wert des Nutzers ersetzt. Soll der Name des Nutzer geändert werden wird zu vor überprüft ob der neue Name schon vergeben ist, in diesem Fall kommt ein Fehler zurück. Konnten die Änderungen durchgeführt werden liefert das XQuery ein `true` und den HTTP-Statuscode 200 (Ok) zurück. Im Fehlerfall liefet es hingegen `false` und den HTTP-Statuscode 400 (Bad Request), falls die Änderung nicht durchgeführt werden konnte, oder 403 (Forbidden), falls der Datenbank-Login fehlschlägt. Wird das XQuery mit einer nicht zulässigen Methode auf gerufen, wird der HTTP-Statuscode 405 (Method Not Allowed) mit den erlaubten Methoden zurückgegeben.

#### login
**URL:** exist/positiontrack/login  
**Methode:** POST  
**Request-Body:** `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user></data>`  
**Doc:** Das XQuery überprüft ob ein Nutzer mit dem übergebenen Nutzernamen existiert. Ist dies der Fall wird überprüft ob das Passwort dieses Nutzer mit dem übergebenen Passwort übereinstimmt. Ist auch dies so gibt das XQuery ein `true` und den HTTP-Statuscode 200 (Ok) zurück. In den anderen Fällen wird `false` und der HTTP-Statuscode 403 (Forbidden) zurückgegeben. Wird das XQuery mit einer nicht zulässigen Methode auf gerufen, wird der HTTP-Statuscode 405 (Method Not Allowed) mit den erlaubten Methoden zurückgegeben.

### XQueries für die Devices
#### createDevice
**URL:** exist/positiontrack/createDevice  
**Methode:** POST  
**Request-Body:** `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><device><clientMac>MAC</clientMac><name>DEVICENAME</name><color>COLOR</color></device></data>`  
**Doc:** Das XQuery überprüft zu erst ob es einen Nutzer mit dem übergebenen Nutzernamen gibt und wenn dies der Fall ist weiterhin ob das Passwort dieses Nutzers mit dem übergebenen Passwort übereinstimmt. Nur wenn dies der Fall ist wird überprüft ob für diesen Nutzer schon ein Device mit der übergebenen ClientMAC existiert oder es schon für ein anderen Nutzer registiert ist. Ist das Device noch nicht vorhanden oder für einen anderen Nutzer registiert wird mit den übergebenen Daten des Device ein neuer Eintrag in der Device-Liste des Nutzers angelegt und das dazugehörige XML-Dokument erzeugt. In diesem Fall gibt das XQuery ein `true` und den HTTP-Statuscode 201 (Created) zurück. Im Fehlerfall wird `false` und der HTTP-Statuscode 400 (Bad Request) zurückgegeben, falls das Device nicht angelegt werden konnte, oder der HTTP-Statuscode 403 (Forbidden), falls der Datenbank-Login fehlschlägt. Wird das XQuery mit einer nicht zulässigen Methode auf gerufen, wird der HTTP-Statuscode 405 (Method Not Allowed) mit den erlaubten Methoden zurückgegeben.

#### updateDevice
**URL:** exist/positiontrack/updateDevice  
**Methode:** POST  
**Request-Body:** `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><device><clientMac>MAC</clientMac></device><update>*Tags die geupdatet werden sollen (<name/> oder <color/>)*</update></data>`  
**Doc:** Das XQuery überprüft zu erst ob es einen Nutzer mit dem übergebenen Nutzernamen gibt und wenn dies der Fall ist weiterhin ob das Passwort dieses Nutzers mit dem übergebenen Passwort übereinstimmt. Nur wenn das der Fall ist wird überprüft ob für diesen Nutzer ein Device mit der übergebenen ClientMAC registriert ist. Wenn dem so ist werden die Werte dieses Devices mit den in dem `<update>`-Tag des Request-Body übergebenen Werte geupdatet. Ist das Update erfolgrich liefert das XQuery `true` und den HTTP-Statuscode 200 (Ok) zurück und ansonsten `false` und den HTTP-Statuscode 400 (Bad Request), wenn das Update nicht durchgeführt werden konnte, oder den HTTP-Statuscode 403 (Forbidden), falls der Datenbank-Login fehlschlägt. Wird das XQuery mit einer nicht zulässigen Methode auf gerufen, wird der HTTP-Statuscode 405 (Method Not Allowed) mit den erlaubten Methoden zurückgegeben.

#### deleteDevice
**URL:** exist/positiontrack/deleteDevice  
**Methode:** POST  
**Request-Body:** `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><device><clientMac>MAC</clientMac></device></data>`  
**Doc:** Das XQuery überprüft zu erst ob es einen Nutzer mit dem übergebenen Nutzernamen gibt und wenn dies der Fall ist weiterhin ob das Passwort dieses Nutzers mit dem übergebenen Passwort übereinstimmt. Nur wenn das der Fall ist wird überprüft ob für diesen Nutzer ein Device mit der übergebenen ClientMAC registriert ist. Wenn dem so ist wird dieser Eintrag aus der Device-Liste des Nutzers entfernt und gleichzeitig das zugehörige XML-Dokument aus der Datenbank gelöscht. Ist das Löschen erfolgrich liefert das XQuery `true` und den HTTP-Statuscode 200 (Ok) zurück und ansonsten `false` und den HTTP-Statuscode 400 (Bad Request), wenn das Löschen nicht durchgeführt werden konnte, oder den HTTP-Statuscode 403 (Forbidden), falls der Datenbank-Login fehlschlägt. Wird das XQuery mit einer nicht zulässigen Methode auf gerufen, wird der HTTP-Statuscode 405 (Method Not Allowed) mit den erlaubten Methoden zurückgegeben.


### XQueries für die Zones
#### createZone
**URL:** exist/positiontrack/createZone  
**Methode:** POST  
**Request-Body:** `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><device><clientMac>MAC</clientMac></device><zone><name>ZONENAME</name><restricted>BOOLEAN</restricted><longitude>FLOAT</longitude><latitude>FLOAT</latitude><radius>FLOAT</radius></zone></data>`  
**Doc:** Das XQuery überprüft zu erst ob es einen Nutzer mit dem übergebenen Nutzernamen gibt und wenn dies der Fall ist weiterhin ob das Passwort dieses Nutzers mit dem übergebenen Passwort übereinstimmt. Nur wenn dies der Fall ist wird überprüft ob für diesen Nutzer ein Device mit der übergebenen ClientMAC existiert. Wenn auch dies der Fall ist wird noch geprüft ob für dieses Device bereists eine Zone mit dem übergebenen Namen existiert. Ist noch keine solche Zone vorhanden wird mit den übergebenen Daten der Zone ein neuer Eintrag in der Zonen-Liste des Devices angelegt. In diesem Fall gibt das XQuery ein `true` und den HTTP-Statuscode 201 (Created) zurück. Im Fehlerfall wird `false` und der HTTP-Statuscode 400 (Bad Request) zurückgegeben, falls das Device nicht angelegt werden konnte, oder der HTTP-Statuscode 403 (Forbidden), falls der Datenbank-Login fehlschlägt. Wird das XQuery mit einer nicht zulässigen Methode auf gerufen, wird der HTTP-Statuscode 405 (Method Not Allowed) mit den erlaubten Methoden zurückgegeben.

#### updateZone
**URL:** exist/positiontrack/updateZone
**Methode:** POST  
**Request-Body:** `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><device><clientMac>MAC</clientMac></device><zone><name>ZONENAME</name></zone><update>*Tags die geupdatet werden sollen (<name/>, <restricted/>, <longitude/>, <latitude/> und <radius/>)*</update></data>`  
**Doc:** Das XQuery überprüft zu erst ob es einen Nutzer mit dem übergebenen Nutzernamen gibt und wenn dies der Fall ist weiterhin ob das Passwort dieses Nutzers mit dem übergebenen Passwort übereinstimmt. Nur wenn dies der Fall ist wird überprüft ob für diesen Nutzer ein Device mit der übergebenen ClientMAC existiert. Wenn auch dies der Fall ist wird noch geprüft ob für dieses Device eine Zone mit dem übergebenen Namen existiert. Existiert eine solche Zone wird diese mit den Werte aus dem `update`-Tag des Request-Body geupdatet. Beinhaltete das Udpade auch eine Namesänderung der Zone wird zu vor geprüft, dass keine andere Zone mit dem neuen Name für das Device existiert. Wurde das Update erfolgreich ausgeführt gibt das XQuery ein `true` und den HTTP-Statuscode 200 (Ok) zurück und ansonsten `false` und den HTTP-Statuscode 400 (Bad Request), wenn das Update nicht durchgeführt werden konnte, oder den HTTP-Statuscode 403 (Forbidden), falls der Datenbank-Login fehlschlägt. Wird das XQuery mit einer nicht zulässigen Methode auf gerufen, wird der HTTP-Statuscode 405 (Method Not Allowed) mit den erlaubten Methoden zurückgegeben.

#### deleteZone
**URL:** exist/positiontrack/deleteZone  
**Methode:** POST  
**Request-Body:** `<data><user><username>USERNAME</username><userpassword>PASSWORD</userpassword></user><device><clientMac>MAC</clientMac></device><zone><name>ZONENAME</name></zone></data>`  
**Doc:** Das XQuery überprüft zu erst ob es einen Nutzer mit dem übergebenen Nutzernamen gibt und wenn dies der Fall ist weiterhin ob das Passwort dieses Nutzers mit dem übergebenen Passwort übereinstimmt. Nur wenn dies der Fall ist wird überprüft ob für diesen Nutzer ein Device mit der übergebenen ClientMAC existiert. Wenn auch dies der Fall ist wird noch geprüft ob für dieses Device eine Zone mit dem übergebenen Namen existiert. Existiert eine solche Zone wird diese aus der Zonen-Liste des Devices gelöscht. Wurde das Löschen erfolgreich ausgeführt gibt das XQuery ein `true` und den HTTP-Statuscode 200 (Ok) zurück und ansonsten `false` und den HTTP-Statuscode 400 (Bad Request), wenn das Löschen nicht durchgeführt werden konnte, oder den HTTP-Statuscode 403 (Forbidden), falls der Datenbank-Login fehlschlägt. Wird das XQuery mit einer nicht zulässigen Methode auf gerufen, wird der HTTP-Statuscode 405 (Method Not Allowed) mit den erlaubten Methoden zurückgegeben.

