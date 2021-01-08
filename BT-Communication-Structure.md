## Brief Description of Bytes

* A byte is usually represented in _hexadecimal_ format, or Hex for short.   
* Hex numeral system is the base 16 representation of number values.
* It is called base 16 as it is represented in a range of 16 Values: 0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F   

| Integer | Hex | Binary |   
| :--: | :-: | :----: |   
| 0 | 0 | 0000 |       
| 1 | 1 | 0001 |       
| 2 | 2 | 0010 |       
| 3 | 3 | 0011 |       
| 4 | 4 | 0100 |       
| 5 | 5 | 0101 |       
| 6 | 6 | 0110 |       
| 7 | 7 | 0111 |       
| 8 | 8 | 1000 |       
| 9 | 9 | 1001 |       
| 10 | A | 1010 |     
| 11 | B | 1011 |       
| 12 | C | 1100 |       
| 13 | D | 1101 |       
| 14 | E | 1110 |       
| 15 | F | 1111 |         

* As opposed to binary, which is base 2, as it represented with two values: 1 or 0
* Bytes are generally represented as a pair of 4 bit arrays with the prefix _"0x"_ : i.e. 0xFA = 1111 1010   
> NOTE : 8 bits is referred to as a _byte_, and 4 bits is referred to as a _nibble_.

## Project - BT Communication Structure
__All messages will be 8 bytes long__   
### Requests & Response payloads
* _"Request"_ will be used to refer to messages sent from the Pi   
   * The status byte will just be empty in requests
* _"Response"_ will be used to refer to messages sent from the Arduino  
   * The status byte in the response will help with error messaging:  

      | bit7 | bit6 | bit5 | bit4 | bit3 | bit2 | bit1 | bit0 |  
      | :----------: | :----------: | :----------: | :----------: | :----------: | :----------: | :----------: | :----------: |   
      | byte0 error | byte1 error | byte2 error | byte4 error | byte5 error | byte6 error | byte7 error | Fail (1)/Success(0) |

### Full Request structure   
> Example : [FA,8A,00,00,00,00,00,00]   

| Description | [byte 0] | [byte 1] | [byte 2] | [byte 3] | [byte 4]| [byte 5] | [byte 6] | [byte 7] |   
| :--------------------: | :--------------------: | :--------------------: | :--------------------: | :--------------------: | :--------------------: | :--------------------: | :--------------------: | :--------------------: |  
| sanity bt | Command | Dummy | Dummy | Dummy | Dummy | Dummy | Reserve | Status |  
| sanity servo | Command | Dummy | Dummy | Dummy | Dummy | Dummy | Reserve | Status |  
| sanity sensor | Command | Dummy | Dummy | Dummy | Dummy | Dummy | Reserve | Status |  
| sanity servo/sensor | Command | Dummy | Dummy | Dummy | Dummy | Dummy | Reserve | Status |  
| sanity PID | Command | Dummy | Dummy | Dummy | Dummy | Dummy | Reserve | Status |  
| Run PID controller | Command | Start Angle/ Target Angle | Algorithm | K<sub>p</sub> | K<sub>i</sub> | K<sub>d</sub> | Reserve | Status |  

### Command Byte - Sanity Check BT 
* bit7 : test type flag [1 = sanity check, 0 = regular PID run] 
* bit6 : always 0   
#### Sanity
   * bit5 & bit 4 : test type   

   | bit5 | bit4 | sanity check |    
   | :-: | :-: | :--------------------: |    
   | 0 | 0 | BT Echo |     
   | 0 | 1 | Servo Position |     
   | 1 | 0 | Sensor Read |     
   | 1 | 1 | Tilt & measure |    

   <ins>Sero Position</ins>
   * bit3, bit2, bit1, bit0 : Servo Target Angle   

   | bit3 | bit2 | bit1 | bit0 | angle |
   | :-: | :-: | :-: | :-: | :-----: |   
   | 1 | 1 | 0 | 0 | 180 |   
   | 1 | 0 | 0 | 0 | 150 |   
   | 0 | 1 | 0 | 0 | 120 |   
   | 0 | 0 | 0 | 0 | 90 |   
   | 0 | 0 | 0 | 1 | 60 |    
   | 0 | 0 | 1 | 0 | 30 |   
   | 0 | 0 | 1 | 1 | 0 |   
   | 0 | 1 | 1 | 0 | sweep |      

   <ins>Tilt & Measure</ins>
   * bit3 Tile direction [1 = full left tilt, 0 = full right tilt]   
   * bit2, bit1, bit0     

   | bit3 | bit2 | bit1 | wait time |
   | :-: | :-: | :-: | :-: |    
   | 0 | 0 | 1 | 5s |    
   | 0 | 1 | 0 | 10s |    
   | 1 | 0 | 0 | 15s |          

  
#### Sanity Check Command Bytes (Full)

   | Hex | Binary | Test Type | Action | Details |
   | :----: | :---------:| :--------------------: | :----------------------------------------: | :----------------------------------------: |
   | 0x8X | 1000XXXX | BT Echo | Blue LED on Arduino should blink | the last 4 bits can be anything |   
   | 0x9B | 10011100 | Adjust Servo | Servo adjusts to 180 degrees |   |
   | 0x98 | 10011000 | Adjust Servo | Servo adjusts to 150 degrees |   |
   | 0x94 | 10010100 | Adjust Servo | Servo adjusts to 120 degrees |   |
   | 0x90 | 10010000 | Adjust Servo | Servo adjusts to 90 degrees |   |
   | 0x92 | 10010010 | Adjust Servo | Servo adjusts to 60 degrees |   |
   | 0x91 | 10010001 | Adjust Servo | Servo adjusts to 30 degrees |   |
   | 0x93 | 10010011 | Adjust Servo | Servo adjusts to 0 degrees |   |
   | 0x96 | 10000110 | Adjust Servo | Servo should loop from 0-180 degrees twice |   |
   | 0xAX | 1100XXXX | Read Sensor | Yellow LED on Arduino should blink | the last 4 bits can be anything | 