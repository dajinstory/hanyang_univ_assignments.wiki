## how to use pointers for memory allocation
Malloc() 함수 등을 사용하여 원하는 타입으로 원하는 만큼 할당 가능합니다.
C 언어 기준으로는 다음과 같습니다.  
Data = ([원하는 데이터 타입]*)malloc(sizeof([원하는 데이터 타입])*사이즈) 등으로 사용 가능합니다.


## How to use pointers to function
Int mul()   
Int add()   
Int sub()   
Int div()   
등의 함수를 만들어놓고,   
Int(*func)()=mul   
Func=add  
Func=Sub    
등으로 바꾸어 가며 사용이 가능합니다.

   
   
## 3.5, 3.6, 4.2 code로 작성하였습니다.

## 4.5
코드로 작성하였으나, 계산오류가 있어서 직접 계산하였습니다.   

## 4.12
v: 30.484373 ± 2.776149