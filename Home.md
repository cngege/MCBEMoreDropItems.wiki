*开发者！！！*

### 如何找到函数 Block::playerDestory()

- 正则表达式查找 Minecraft.Windows.c 文件字符串： `\(a2, \*\(float \*\)\(v\d\d \+ 12\)\);` 
- 字符串查找 Minecraft.Windows.c 文件字符串：`, a3, a1, (__int64)&v`, 不稳定：`(v20, v10, a3, a1, (__int64)&v25, (__int64)v27);` 