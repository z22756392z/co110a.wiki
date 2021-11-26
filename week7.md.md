## Multi

```code
M[2] = 0;
int i = M[1];
(LOOP)
    if(i == 0)
        break;
    i = M[0];
    M[2] = M[2] + D;
    M[1] = M[1] - 1;
    i = M[1];
 goto LOOP
```

![image](https://github.com/z22756392z/co110a/blob/master/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-11-26%20160203.png)

## Fill
```code
//input 24576  
//screen 16384 ~ 24576   8192
//JEQ if out = 0 jump

@8192
M = A

@24576
D = M

@16
D;JEQ

@8192   //black
D = M
M = M - 1
@0
D;JEQ
@16384
A = D + A
M = -1
@6
0;JMP

@8192   //white
D = M
M = M - 1
@0
D;JEQ
@16384
A = D + A
M = 0
@16
0;JMP
```
![image](https://github.com/z22756392z/co110a/blob/master/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-11-26%20220846.png)