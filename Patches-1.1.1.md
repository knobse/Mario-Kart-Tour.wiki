<p align="center"> Patches 1.1.1 </p>

***

**Jailbreak Bypass :** app doesn't crash anymore on JB devices

| | | Notes |
| - | - | - |
| **Offset**           | 0x1018A6A78 | |
| **Patch**            | 0xC0035FD6  | RET |

***

**Coins :** more coin rewards after a race (op in coin rush) 

| | | Notes |
| - | - | - |
| **Offset**           | 0x1023A2C18 | MOV             X1, X21 |
| **Patch**            | 0xA1924191  | ADD	X1, X21, #0x64, LSL #12 = 100 |

***

**Tickets :** spend some tickets(1) to get more even more tickets(100) [in race & in store]

| | | Notes |
| - | - | - |
| **Offset**           | 0x101C10E38 | SUB             W1, W0, #1 |
| <div align="right">_AND_</div> | 0x101BFB174 | SUB             W1, W0, W20 |
| <div align="right">_AND_</div> | 0x102C6451C | SUB             W1, W0, #1 |
| <div align="right">_AND_</div> | 0x102420774 | SUB             W1, W0, W19 |
| **Patch**            | 0x01900111  | ADD	W1, W0, #0x64 = 100  |

***

**Multi Items :** a lot is happening here:  

| | | Notes |
| - | - | - |
| **Offset**           | 0x102166538 | ADD             W1, W26, W24 |
| **Patch**            | 0x01934111  | ADD	W1, W24, #0x64, LSL #12 |

