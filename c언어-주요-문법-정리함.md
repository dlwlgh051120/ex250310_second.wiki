C 언어의 주요 문법을 간략하게 정리해 드리겠습니다:

### 1. **기본 구조**
C 언어 프로그램은 기본적으로 `main` 함수에서 시작합니다.

```c
#include <stdio.h>

int main() {
    printf("Hello, World!\n");
    return 0;
}
```

- `#include <stdio.h>`: 표준 입출력 라이브러리 포함.
- `int main()`: 프로그램의 시작점, 반환형은 `int`.
- `printf()`: 출력 함수.
- `return 0;`: 프로그램 종료 시 0을 반환.

### 2. **변수 선언과 데이터 타입**
C 언어에서 사용되는 주요 데이터 타입은 `int`, `float`, `char`, `double` 등입니다.

```c
int a = 5;      // 정수형 변수
float b = 3.14;  // 실수형 변수
char c = 'A';    // 문자형 변수
```

- `int`: 정수형
- `float`: 실수형 (단정도)
- `double`: 실수형 (배정도)
- `char`: 문자형

### 3. **연산자**
- **산술 연산자**: `+`, `-`, `*`, `/`, `%`
- **비교 연산자**: `==`, `!=`, `>`, `<`, `>=`, `<=`
- **논리 연산자**: `&&` (AND), `||` (OR), `!` (NOT)
- **대입 연산자**: `=`, `+=`, `-=`, `*=`, `/=`, `%=` 등

```c
int x = 5;
x += 2;  // x = x + 2
```

### 4. **조건문 (if, else, switch)**
- **if 문**

```c
if (x > 0) {
    printf("x는 양수입니다.\n");
} else {
    printf("x는 음수입니다.\n");
}
```

- **switch 문**

```c
switch (x) {
    case 1:
        printf("x는 1입니다.\n");
        break;
    case 2:
        printf("x는 2입니다.\n");
        break;
    default:
        printf("x는 1이나 2가 아닙니다.\n");
}
```

### 5. **반복문 (for, while, do-while)**

- **for 문**

```c
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}
```

- **while 문**

```c
int i = 0;
while (i < 5) {
    printf("%d\n", i);
    i++;
}
```

- **do-while 문**

```c
int i = 0;
do {
    printf("%d\n", i);
    i++;
} while (i < 5);
```

### 6. **함수**
함수는 코드를 재사용하기 위한 방법으로 정의됩니다.

```c
#include <stdio.h>

int add(int x, int y) {
    return x + y;
}

int main() {
    int result = add(3, 4);
    printf("결과: %d\n", result);
    return 0;
}
```

### 7. **배열**
배열은 같은 타입의 데이터를 연속적으로 저장할 수 있는 자료형입니다.

```c
int arr[5] = {1, 2, 3, 4, 5};
printf("%d\n", arr[2]);  // 3 출력
```

### 8. **포인터**
포인터는 변수의 메모리 주소를 저장하는 변수입니다.

```c
int a = 10;
int *ptr = &a;  // a의 주소를 ptr에 저장
printf("%d\n", *ptr);  // 10 출력
```

### 9. **구조체 (Struct)**
구조체는 여러 데이터 타입을 하나로 묶는 사용자 정의 자료형입니다.

```c
struct Person {
    char name[50];
    int age;
};

int main() {
    struct Person p1 = {"John", 25};
    printf("이름: %s, 나이: %d\n", p1.name, p1.age);
    return 0;
}
```

### 10. **메모리 할당 (동적 메모리 할당)**
동적 메모리 할당은 `malloc`, `calloc`, `free` 등을 통해 이루어집니다.

```c
#include <stdlib.h>

int *arr = (int *)malloc(5 * sizeof(int));  // 5개의 정수 크기만큼 메모리 할당
if (arr != NULL) {
    // 메모리 할당 성공
    free(arr);  // 메모리 해제
}
```

### 11. **파일 입출력**
파일을 읽고 쓰기 위한 기본 함수는 `fopen`, `fclose`, `fread`, `fwrite`, `fprintf`, `fscanf` 등이 있습니다.

```c
#include <stdio.h>

int main() {
    FILE *fp = fopen("example.txt", "w");
    if (fp != NULL) {
        fprintf(fp, "Hello, File!\n");
        fclose(fp);
    }
    return 0;
}
```

### 12. **주석**
주석은 코드 설명을 위해 사용됩니다.

- **한 줄 주석**: `//`
- **여러 줄 주석**: `/* ... */`

```c
// 이것은 한 줄 주석입니다.

/*
   이것은
   여러 줄
   주석입니다.
*/
```

이것은 C 언어의 주요 문법을 간단히 정리한 것입니다. 더 세부적인 사항이나 궁금한 부분이 있으면 언제든지 질문 주세요!