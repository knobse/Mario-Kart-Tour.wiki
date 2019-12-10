<p align="center"> Patches 1.0.1 </p>

***

| What             | Offset      | Patch      | Offset ASM  | Patch ASM  |
| ---------------- | ----------- | ---------- | ----------- | ---------- |
| Jailbreak Bypass | 100b312a8 | e40304aa | NOP | MOV	X4, X4 |
|  | 100b312d4 | e70307aa | NOP | MOV	X7, X7 |
|  | 100b31458 | c0031fd6 | RET | BR	X30 |
|  | 1001d0228 | c0033fd6 | RET | BLR	X30 |
|  | 10226c3e8 | c0031fd6 | RET | BR	X30 |
|  | 100187ce4 | 4a010acb | MOV	X10, #0 | SUB	X10, X10, X10 |
|  | 101759eb0 | c0031fd6 | RET | BR	X30 |
|  | 101dcb698 | c0033fd6 | RET | BLR	X30 |
|  | 10219765c | 000000cb | MOV	X0, #0 | SUB	X0, X0, X0 |
|  | 102197664 | 630003cb | MOV	X3, #0 | SUB	X3, X3, X3 |
|  | 1023da9d8 | 210001cb | MOV	X1, #0 | SUB	X1, X1, X1 |
|  | 10006bbfc | 210001ca | MOV	X1, #0 | EOR	X1, X1, X1 |
|  | 101046728 | c0033fd6 | RET | BLR	X30 |
|  | 100bd5060 | e80308aa | NOP | MOV	X8, X8 |
|  | 100b88480 | c0033fd6 | RET | BLR	X30 |
|  | 102366fc0 | 210001cb | MOV	X1, #0 | SUB	X1, X1, X1 |
|  | 1000a71d8 | 210001cb | MOV	X1, #0 | SUB	X1, X1, X1 |
|  | 1002c0e6c | 000000ca | MOV	X0, #0 | EOR	X0, X0, X0 |
|  | 1002c0e74 | c0031fd6 | RET | BR	X30 |
|  | 100101994 | 210001cb | MOV	X1, #0 | SUB	X1, X1, X1 |
|  | 1020dd24c | 210001cb | MOV	X1, #0 | SUB	X1, X1, X1 |
|  | 1020dd26c | c0033fd6 | RET  | BLR	X30 |
|  | 1010f7804 | 630003cb | MOV	X3, #0 | SUB	X3, X3, X3 |
|  | 1010f7834 | 630003cb | MOV	X3, #0 | SUB	X3, X3, X3 |
|  | 1010f7860 | 420002ca | MOV	X2, #0 | EOR	X2, X2, X2 |
|  | 1010f78c4 | 420002ca | MOV	X2, #0 | EOR	X2, X2, X2 |
| -> | 1025EDB40 | C0035FD6 |  | RET |
|  | 1010f793c | c0033fd6 | RET | BLR	X30 |
|  | 1010f794c | 2100014b | MOV	W1, #0 | SUB	W1, W1, W1 |
|  | 1010f79b0 | 4200024b | MOV	W2, #0 | SUB	W2, W2, W2 |
|  | 1010f79b8 | b502154b | MOV	W21, #0 | SUB	W21, W21, W21 |
|  | 1010f79c8 | e50305aa | NOP | MOV	X5, X5 |
|  | 10023cbdc | c0031fd6 | RET | BR	X30 |
|  | 10101182c | c0033fd6 | RET | BLR	X30 |
|  | 101d0900c | c0031fd6 | RET | BR	X30 |
|  | 1016462e8 | c0033fd6 | RET | BLR	X30 |
|  | 101553c34 | c0031fd6 | RET | BR	X30 |
|  | 10219a308 | 1803184b | MOV	W24, #0 | SUB	W24, W24, W24 |
|  | 10219a394 | 210001ca | MOV	X1, #0 | EOR	X1, X1, X1 |
|  | 10219a3b0 | f70217cb | MOV	X23, #0 | SUB	X23, X23, X23 |
|  | 10219a3fc | 000000cb | MOV	X0, #0 | SUB	X0, X0, X0 |
|  | 10219a408 | 630003cb | MOV	X3, #0 | SUB	X3, X3, X3 |
|  | 10219a45c | 000000ca | MOV	X0, #0 | EOR	X0, X0, X0 |
|  | 10219a468 | 630003ca | MOV	X3, #0 | EOR	X3, X3, X3 |
|  | 10219a558 | d60216cb | MOV	X22, #0 | SUB	X22, X22, X22 |
|  | 10219a58c | d60216cb | MOV	X22, #0 | SUB	X22, X22, X22 |
|  | 10219a5e8 | 210001ca | MOV	X1, #0 | EOR	X1, X1, X1 |
|  | 10219a610 | c0031fd6 | RET | BR	X30 |
|  | 10219a62c | 420002cb | MOV	X2, #0 | SUB	X2, X2, X2 |
|  | 10219a6cc | 1803184a | MOV	W24, #0 | EOR	W24, W24, W24 |
|  | 10219a6d0 | f70217ca | MOV	X23, #0 | EOR	X23, X23, X23 |
|  | 1028ccc70 | 4200024b | MOV	W2, #0 | SUB	W2, W2, W2 |
|  | 10197b670 | c0031fd6 | RET | BR	X30 |
|  | 102ab522c | c0031fd6 | RET | BR	X30 |
|  | 101091840 | c0031fd6 | RET | BR	X30 |
|  | 10033afd4 | 210001ca | MOV	X1, #0 | EOR	X1, X1, X1 |
|  | 10018c9b8 | 420002cb | MOV	X2, #0 | SUB	X2, X2, X2 |
|  | 100186df4 | 210001cb | MOV	X1, #0 | SUB	X1, X1, X1 |
|  | 100c2ff1c | c0033fd6 | RET | BLR	X30 |
|  | 102797434 | b50215cb | MOV	X21, #0 | SUB	X21, X21, X21 |
|  | 10279745c | 210001cb | MOV	X1, #0 | SUB	X1, X1, X1 |
|  | 102797490 | c0031fd6 | RET | BR	X30 |
|  | 101177c4c | 080108ca | MOV	X8, #0 | EOR	X8, X8, X8 |
