# Numerical Analysis

## hw4
- find the value R that satisfies the condition f(R)=0.01. (for each EPSILON value of 1e-4 and 1e-6)
- solve the problems: 8_32, 8_36

#### Quick Start
```
cd hw4
gcc -o main main.c -lm
./main
```

#### Additional Works
- method pointer and structure
```
# main.c
typedef float(*method_ptr)(funcdPtr, float, float, float, int*);

// method struct
typedef struct method{
	method_ptr ptr;
	char* name;
}method;

method methods[6] = {
	{rtbis, "Bisection"}, 
	{rtflsp, "Linear Interpolation"}, 
	{rtsec, "Secant"}, 
	{rtnewt, "Newton-Raphson"}, 
	{rtsafe, "Newton with Bracketing"},
	{muller, "Muller"}
};


# methods.c
void zbrak(void (*funcd)(float, float *, float *), float x1, float x2, int n, float xb1[], float xb2[], int *nb);
float rtbis(void (*funcd)(float, float *, float *), float x1, float x2, float xacc, int* iter);
float rtflsp(void (*funcd)(float, float *, float *), float x1, float x2, float xacc, int* iter);
float rtsec(void (*funcd)(float, float *, float *), float x1, float x2, float xacc, int* iter);
float rtnewt(void (*funcd)(float, float *, float *), float x1, float x2, float xacc, int* iter);
float rtsafe(void (*funcd)(float, float *, float *), float x1, float x2, float xacc, int* iter);
float muller(void (*funcd)(float, float *, float *), float x1, float x2, float xacc, int* iter);
```
method 함수의 인자값 규격을 통일하여 같은 형태를 띄게 만들었습니다.   
미분한 방정식이 필요한 method와 미분한 방정식이 필요하지 않은 method를 하나의 형태로 정리하고자 했습니다.   

1. 처음에는 기존의 method 함수의 코드를 수정하지 않고, 함수 내에 새로운 함수를 선언하여 사용하고자 하였으나, 관련된 방식을 찾으려 해도 찾을 수 없었습니다. 후에 더 찾아보니 c언어의 경우 nested한 방식의 코드를 지원하지 않기 때문에 사실 불가능한 방법이었음을 알게 되었습니다.
2. 두번째로 시도한 방식은 void * 타입으로 기존 함수를 한번 wrapping하여 사용하는 것이었습니다. 하지만 이 경우 역시 실패했습니다. return 자료형이 다른 여러 함수를 뭉치는 것은 가능했으나, 결국 argument를 통일하지 않고선 하나의 func pointer 규격으로 맞출 수 없었습니다.
3. 그래서 마지막으로 선택한 방식이 method 함수들의 return타입, 인자타입들을 통일하는 것 이었습니다. 

- function pointer and structure
```
typedef void(*funcdPtr)(float,float*,float*);

typedef struct funcd{
	funcdPtr ptr;
	char* name;
	float lx;
	float rx;
	float xacc;
}funcd;
```
기본적으로 function pointer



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