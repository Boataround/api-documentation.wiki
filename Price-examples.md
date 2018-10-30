Following examples show price posibilities with different parameters. 

Reference for [/price endpoint](https://api.boataround.com#operation--price--slug--get)

***Note***: This example uses existing boat. Availability for boat can change in time, different boat can be used or try to change checkIn & checkOut parameters

### Find boat price in specific dates ###

*/GET request*

Find price of Bali 43 | Tisia from 17th of august, 2019 to 24th of august, 2019

`https://api.boataround.com/v1/price/bali-43-tisia?checkIn=2019-08-17&checkOut=2019-08-24`

***

### Find boat price in USD currency ###

*/GET request*

Find price of Bali 43 | Tisia from 17th of august, 2019 to 24th of august, 2019 in USD currency

`https://api.boataround.com/v1/price/bali-43-tisia?checkIn=2019-08-17&checkOut=2019-08-24`

Allowed currecies are: 

"HUF","USD","NOK","CZK","GBP","PLN","SEK","DKK","EUR","RUB"

***

