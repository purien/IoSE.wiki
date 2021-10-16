### Command structure 
All commands comprise a header: </br>
* one character
* two hexadecimal digits (0123456789ABCDEF)
* All commands are ended by CrLf characters (only Lf is also supported)
### Response structure
* a set of characters, ending by CrLf 
* ERROR notifies an error
### Clear Key
* syntax: **c**xy
* action: clear public/private keys at index xy (00, 01, 02, 03)
* response: OK or ERROR
### Create Key
* syntax: **g**xy 
* action: generate public/private keys at index xy (00, 01, 02, 03)
* response OK or ERROR
### Get public key
* syntax: **p**xy
* action: get public key at index xy
* response:  130 hexadecimal digits (65 bytes) or ERROR
### Get private key
* syntax: **r**xy
* action: get private key at index xy
* response: 64 hexadecimal digits (32 bytes), or ERROR
### Sign data
* syntax: **s**xy[data]
* action: sign data, ECDSA=(R,S) two integer values (2x 32 bytes) 
* response: 64 hexadecimal digits (64 bytes), or ERROR
### Set private key
* syntax **R**xy[data]
* action: set private key at index xy, data up to 64 hexadecimal digits (32 bytes). Depending on smartcard compute public key.
* response: OK or ERROR
### Set public key
* syntax: **P**xy[data]
* action: set public key at index xy, data 130 hexadecimal digits (65 bytes). 
* response: OK or ERROR
### Set BIP32 seed
* syntax: **T**xy[data]
* action: set BIP32 seed, up to 64 hexadecimal digits (32 bytes)
* response: OK or Error

* 