# Numerical Analysis

## hw1 - Comapare the Epsilon of each data types, float and double

#### Quick Start
```
cd MAT3008/hw1    
cmake CMakeLists.txt   
make   
./hw1
```

#### Files
- src/main.c   
compare the epsilon from my code and machine epsilon
- src/my.c   
have the functions to get epsilon
- src/marchar.c   
use the marchar.c in library
- src/marchar_double.c   
modify marchar.c. adjust function to double data type

#### Related Concepts


#### my.c
get_epsilon_n : return the n satisfying Formula 1+2^^(-n)==1   
get_epsilon : return the epsilon value