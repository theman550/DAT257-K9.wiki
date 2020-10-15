# api/users/

GET-parametrar som finns att sätta för att filtrera, alla kombinationer kan sättas och kräver då att : 
Returnerar användarinformation 
userID (user-xxxx..xx) 
email (string)
firstname (string)
lastname (string)

POST-parametrar som ska vara satta för 
Skapar konto och returnerar userID
email (string)
firstname (string)
lastname (string)
password (string) (Hashas innan lagring i databas)

# api/trips/

Get-parametrar som finns att sätta för att filtrera, alla kombinationer kan sättas och kräver då att : 
Returnerar ett json svar med resultaten som uppfyllde filtrena, obs inga filter satta = alla resor
startLocation (string)
destination (string)
price (int) (denna ska göras om till min, max)
tripID (trip-xxxx..xx) <-- Kommer vara på denna formen, men vi skapar den i backend så mer än det behöver ni inte veta.
startTime (Datetime)
seatsAvailable (int)
description (sträng)
userID (user-xxxx..xx) <-- Kommer vara på denna formen, men vi skapar den i backend så mer än det behöver ni inte veta.

Post-parametrar som ska vara satta
Lägger till en resa i databasen och returnerar trip-ID
startLocation (string)
destination (string)
price (int) (denna ska göras om till min, max)
startTime (Datetime)
seatsAvailable (int)
description (sträng)
userID (user-xxxx..xx) <-- Kommer vara på denna formen, men vi skapar den i backend så mer än det behöver ni inte veta.

# api/login/
Får statuskoder tillbaka enbart, ingen json.
GET
Loggar ut användaren
Inga get parametrar

POST-paramtetrar som ska vara satta
loggar in användare med email och password
email(string)
password(string)


# api/book/
* I POST (skapa bokning) ska följande vara satt: 
tripID
seats

Fungerar det returneras 200 samt bookingID, fungerar det inte pga felformatterad data returneras 400, fungerar det inte pga för få platser returneras 400 samt meddelandet "Not enough seats available"

* I GET (hämta alla bokningar för en användare) behövs ingen data.

* I GET sätts bookingID. Vill ni ha alla bookings för en användare, sätt "getAllBookings" till true. 

* I DELETE (radera en bokning) anges endast bookingID
Kan göras genom att man anger bookingID i URLen, typ http://spilg.xyz/api/book/?bookingID=yada **ELLER** genom att skicka med det som data. Returnerar 200.