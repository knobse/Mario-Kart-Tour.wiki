<p align="center"> Patches 1.4.1 </p>

***

**Jailbreak Bypass :** app doesn't crash anymore on JB devices

| | | Notes |
| - | - | - |
| **Offset**           | 0x10274B354 | |
| **Patch**            | 0xC0035FD6  | RET |


***

**Coins :** more coin rewards after a race (op in coin rush) 

| | | Notes |
| - | - | - |
| **Offset**           | 0x102636DCC | |
| **Patch**            | 0xA1924191  | ADD	X1, X21, #0x64, LSL #12 = 100 |

***

**Tickets :** spend some tickets(1) to get more even more tickets(100) [in race & in store]

| | | Notes |
| - | - | - |
| **Offset**           | 0x102541C58 |  |
| <div align="right">_AND_</div> | 0x10227F19C |  |
| <div align="right">_AND_</div> | 0x103612240 |  |
| <div align="right">_AND_</div> | 0x101D32F08 |  |
| **Patch**            | 0x01900111  | ADD	W1, W0, #0x64 = 100  |

***

**Multi Items :** a lot is happening here:  
* **65k** : for all tickets earned & stars after race  
* **max level** : for purchased & won items (characters / karts / gliders)  

| | | Notes |
| - | - | - |
| **Offset**           | 0x103010F68 |  |
| **Patch**            | 0xF87C8052  | MOVZ	W24, #0x3E7 = 999 |