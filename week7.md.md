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
(LOOP1)
    int i = 16384;
    if(M[24576] == 0) {
        goto LOOP1;
     }
    goto LOOP3
(LOOP2)
    if(i >= 24576) goto LOOP1;
    M[i] = 0;
    i++;
    goto LOOP2;
(LOOP3)
    if(i >= 24576) goto LOOP1;
    M[i] = 0;
    i++;
    goto LOOP2;
```
![image](https://github.com/z22756392z/co110a/blob/master/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-11-26%20220846.png)