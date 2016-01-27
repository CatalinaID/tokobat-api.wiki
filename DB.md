User

- String msisdn (PK) 
- String UID
- String session
- String name

Apotek

- long id
- String hash
- String salt
- String address
- String lat
- String lng
- Big Decimal balance

Transaksi

- long id
- String name
- User user
- Apotek apotek
- String imgPath
- String description
- String notes
- String status (waiting accepted, paid, ready, finish, decline)
- Big Decimal total
- String apotekNotes
- boolean readBy



