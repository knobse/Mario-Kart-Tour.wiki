<p align="center"> Patches 1.2.0 </p>

***

**Jailbreak Bypass :** app doesn't crash anymore on JB devices

| | | Notes |
| - | - | - |
| **Offset**           | 0x1018F0248 | |
| **Patch**            | 0xC0035FD6  | RET |

***

**Coins multiplier :** more coin rewards after a race (op in coin rush) 

| | | Notes |
| - | - | - |
| **Offset**           | 0x102DD9A80 | |
| **Patch**            | 0xA1924191  | ADD	X1, X21, #0x64, LSL #12 |
| <div align="right">_OR_</div> | 0xE1FF9FD2  | MOVZ	X1, #0xFFFF |

***

**Tickets :** spend (1) to get more (100)

| | | Notes |
| - | - | - |
| **Offset**           | 0x101808B30 | |
| <div align="right">_AND_</div> | 0x10245C6F0 | |
| <div align="right">_AND_</div> | 0x102874BCC | |
| <div align="right">_AND_</div> | 0x102FA04F8 | |
| **Patch**            | 0x01900111  | ADD	W1, W0, #0x64 = 100 |
| <div align="right">_OR_</div> | 0x018C0111  | ADD	W1, W0, #0x63 = 99  |

***

**Multi Items :** a lot is happening here:  
* **65k** : for all tickets earned & stars after race  
* **max level** : for purchased & won items (characters / karts / gliders)  

| | | Notes |
| - | - | - |
| **Offset**           | 0x1017DE2EC | |
| **Patch**            | 0xF87C8052  | MOVZ	W24, #0x3E7 = 999 |
| <div align="right">_OR_</div> | 0xE1FF9FD2  | MOVZ	X1, #0xFFFF = 65k |