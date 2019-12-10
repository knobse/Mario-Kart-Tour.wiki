<p align="center"> Patches 1.2.0 </p>

***

**Jailbreak Bypass :** app doesn't crash anymore on JB devices

| | | Notes |
| - | - | - |
| **Offset**           | 0x1018F0248 | |
| **Patch**            | 0xC0035FD6  | RET |

***

**Coins :** more coin rewards after a race (op in coin rush) 

| | | Notes |
| - | - | - |
| **Offset**           | 0x102DD9A80 | MOV	X1, X21 |
| **Patch**            | 0xA1924191  | ADD	X1, X21, #0x64, LSL #12 = 100 |
| <div align="right">_OR_</div> | 0xE1FF9FD2  | MOVZ	X1, #0xFFFF = 65k |
| <div align="right">_OR_</div> | 0xE10313AA  | MOV	X1, X19 = start race with 999 end with more|

***

**Tickets :** spend some tickets(1) to get more even more tickets(100) [in race & in store]

| | | Notes |
| - | - | - |
| **Offset**           | 0x101808B30 | SUB	W1, W0, #1 |
| <div align="right">_AND_</div> | 0x10245C6F0 | SUB	W1, W0, W20 |
| <div align="right">_AND_</div> | 0x102874BCC | SUB	W1, W0, #1 |
| <div align="right">_AND_</div> | 0x102FA04F8 | SUB	W1, W0, W19 |
| **Patch**            | 0x01100E11  | ADD	W1, W0, #0x384 = 900 |
| <div align="right">_OR_</div> | 0x01900111  | ADD	W1, W0, #0x64 = 100  |
| <div align="right">_OR_</div> | 0x018C0111  | ADD	W1, W0, #0x63 = 99  |

***

**Multi Items :** a lot is happening here:  
* **65k** : for all tickets earned & stars after race  
* **max level** : for purchased & won items (characters / karts / gliders)  

| | | Notes |
| - | - | - |
| **Offset**           | 0x1017DE2EC | ADD	W1, W26, W24 |
| **Patch**            | 0xF87C8052  | MOVZ	W24, #0x3E7 = 999 |
| <div align="right">_OR_</div> | 0xE1FF9FD2  | MOVZ	X1, #0xFFFF = 65k |