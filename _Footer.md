## 1. 컴파일러와 인터프리터 티이점
- 1. 실행 방식
- 2. 실행 속도
- 3. 오류 처리
- 4. 예시 언어
### 1) 실행 방식
- 컴파일러는 전체 소스 코드를 한 번에 번역해서 
  실행 파일로 만든 후 실행함

- 인터프리터는 한 줄씩 순차적으로 해석하면서 바로 실행함

### 2) 실행 속도
- 컴파일러: 처음에 시간이 좀 걸리지만, 번역된 실행 파일은 빠르게 실행됨

- 인터프리터: 실행할 때마다 해석하니까 느릴 수 있음

### 3) 오류 처리
- 컴파일러: 전체 코드를 다 살펴보고 모든 오류를 한번에 알려줌

- 인터프리터: 오류가 발생한 지점에서 실행이 멈추고 그 전까진 실행됨

### 4) 예시 언어
- 컴파일러: C, C++, Rust, Go 등

- 인터프리터: Python, JavaScript, Ruby 긍

## 2. 사용자 정의 함수 10개

1. #include <stdio.h>

// 환전 함수: 달러를 받아 원화로 환산
int convertToKRW(int dollar)

{
    int exchangeRate = 1426; // 1달러 = 1426원
    return dollar * exchangeRate;
}

int main() 

{
    int dollar;

    printf("달러 금액을 입력하세요: ");
    scanf("%d", &dollar);

    int won = convertToKRW(dollar);

    printf("%d 달러는 %d 원입니다.\n", dollar, won);

    return 0;
}

2. #include <stdio.h>

// 사용자 정의 함수: kg → kcal 계산
int calculateKcal(int kg) 

{
    int kcalPerKg = 7700;
    return kg * kcalPerKg;
}

int main() 

{
    int kg;

    printf("얼마나 찌우고 싶은지 kg 단위로 입력하세요: ");
    scanf("%d", &kg);

    int totalKcal = calculateKcal(kg);

    printf("%d kg를 찌우기 위해서는 총 %d kcal를 섭취해야 합니다.\n", kg, totalKcal);

    return 0;
}


