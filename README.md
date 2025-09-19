# Google Maps 

Geocoding are basically 2 types 
* forward geocoding
* reverse geocoding 

1. Forward Geocoding (Address → Lat/Lng)
* Aapke paas sirf address ho (jaise "Connaught Place, Delhi")
* API se latitude & longitude milega (jaise 28.6315, 77.2167)
* Ye useful hai jab user bas address input kare aur aapko map ya tracking ke liye coordinates

2. Reverse Geocoding (Lat/Lng → Address)

* Aapke paas coordinates ho (jaise 28.6315, 77.2167)
* API se nearest human-readable address milega (jaise "Connaught Place, Delhi, India")
* Ye useful hai jab GPS se location aaye aur user ko understandable address dikhana ho.

# REALLIFE EXAMPLES

📍 Forward Geocoding Scenario:
* Maan lo aap Ola/Uber app use kar rahe ho.
* Aap ne pickup location me likha: "India Gate, New Delhi"

Backend kya karega?

* Address "India Gate, New Delhi" Google Geocoding API me bhejega.
* API se result aayega: { "lat": 28.6129, "lng": 77.2295 }
* Ab backend database me ye lat/lng store karega aur driver ko map par point karega.

Real-life outcome:
Aapne sirf address likha, but driver ke phone me exact pin location dikh gaya

2. Reverse Geocoding (Latitude/Longitude → Address)

📍 Scenario:
* Aap apna live GPS location share karte ho WhatsApp pe.
* Phone GPS se backend ko data milta hai: ➡️ 28.6139, 77.2090
* Ye numbers user ke liye samajhna mushkil hai 😅.

Backend kya karega?
* Google Reverse Geocoding API ko lat/lng bhejega.
* API se output aayega:{ "formatted_address": "Connaught Place, New Delhi, Delhi 110001,India" }
* Ab backend frontend ko ye human-readable address bhej dega.

Real-life outcome:
Instead of "28.6139, 77.2090", aapke dost ko dikhai diya:
➡️ "Near Connaught Place, New Delhi"