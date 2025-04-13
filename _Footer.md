## 1. 컴파일러 언어  인터프리터 언어 비교

| 항목          | 컴파일러 언어                                 | 인터프리터 언어                           |
|---------------|-----------------------------------------------|-------------------------------------------|
| 실행 방식     | 전체 코드를 **한 번에 기계어로 번역** 후 실행    | 코드를 **한 줄씩 읽고 바로 실행**           |
| 실행 속도     | 빠름 (기계어로 변환되어 있음)                    | 느릴 수 있음 (계속 해석하며 실행됨)         |
| 에러 확인     | 전체 컴파일 시점에 에러 확인 가능               | 실행 중간에도 에러 발생 가능               |
| 예시 언어     | C, C++, Java, Rust                          | Python, JavaScript, Ruby, PHP             |

## 2. 사용자 정의 함수 10개

1.
#include <stdio.h>

// 환전 함수: 달러를 받아 원화로 환산
int convertToKRW(int dollar) {
    int exchangeRate = 1426; // 1달러 = 1426원
    return dollar * exchangeRate;
}

int main() {
    int dollar;

    printf("달러 금액을 입력하세요: ");
    scanf("%d", &dollar);

    int won = convertToKRW(dollar);

    printf("%d 달러는 %d 원입니다.\n", dollar, won);

    return 0;
}

2.
#include <stdio.h>

// 사용자 정의 함수: kg → kcal 계산
int calculateKcal(int kg) {
    int kcalPerKg = 7700;
    return kg * kcalPerKg;
}

int main() {
    int kg;

    printf("얼마나 찌우고 싶은지 kg 단위로 입력하세요: ");
    scanf("%d", &kg);

    int totalKcal = calculateKcal(kg);

    printf("%d kg를 찌우기 위해서는 총 %d kcal를 섭취해야 합니다.\n", kg, totalKcal);

    return 0;
}

3.
#include <stdio.h>
// 소비 계산
int CalculatingCost(int cost, int amount) {
    int total = 0;
    total += cost*amount;
    return total;
}

int main() {
    int cost;
    printf("물품의 가격: \n");
    scanf("%d", &cost);

    int amount;
    printf("물품의 개수: \n");
    scanf("%d", &amount);

    int sum = CalculatingCost(cost, amount);
    printf("소비한 돈의 총량: %d\n", sum);
    return 0;
}

4.
#include <stdio.h>
// 할인 가격 계산
int DiscountedCost(int cost, int amount, float rate) {
    float discountedCost = cost * (1 - rate / 100.0);
    int total = discountedCost * amount;
    return total;
}

int main() {
    int cost, amount;
    float rate;

    printf("물품의 가격: ");
    scanf("%d", &cost);

    printf("물품의 개수: ");
    scanf("%d", &amount);

    printf("할인율: ");
    scanf("%f", &rate);

    int finalCost = DiscountedCost(cost, amount, rate);
    printf("할인된 총액: %d원\n", finalCost);

    return 0;
}

5.제곱미터>평수 변환

```cpp
#include <iostream>
#include <iomanip>

double sqm_py(double sqm) {
    return sqm / 3.3;
}
```
6.화씨>>섭씨 변환

```cpp
#include <iostream>
#include <iomanip>

double f_to_c(double f) {
    return (f - 32) * 5.0 / 9.0;
}

```
7.복리 계산기
```c
#include<stdio.h>

void CompoundInterest();

int main(void)
{
    CompoundInterest();

    return 0;
}

void CompoundInterest()
{
    float days, money, rev;
    printf("초기 금액 (원) : ");
    scanf_s("%f", &money);
    printf("기간 (일) : ");
    scanf_s("%f", &days);
    printf("수익률 (%%): ");
    scanf_s("%f", &rev);

    float sum = money, num, num1 = 0;

    for (int i = 0; i < days; i++)
    {
        num = sum * (rev / 100);
        sum += num;
        num1 += (num / money) * 100;
        printf("%d일 | 수익: %.f원 | 총 자산: %.f원 | 수익률 %.2f%%\n", i + 1, num, sum, num1);
    }
}
```
8.손실 계산기
```c
#include<stdio.h>

void Loss();

int main(void)
{
    Loss();

    return 0;
}

void Loss()
{
    float money1, money2, num;
    printf("초기 금액 (원) : ");
    scanf_s("%f", &money1);
    printf("손실 금액 (원) : ");
    scanf_s("%f", &money2);
    num = money1 - money2;
    printf("앞으로 %.2f%%의 수익을 내야합니다.\n", (money2 / num) * 100);
}
```
9.재밌는 C언어
```c
#include<stdio.h>

void Fun(int n);

int main(void)
{
   Fun(10);

   return 0;
}

void Fun(int n)
{
   for (int i = 0; i < n; i++)
   {
      printf("C언어 공부는 정말 재밌어!!\n");
   }
}
```
10.월만원 연복리5프로 10년납
```cpp
#include <iostream>
#include <cmath>     // pow 함수
#include <iomanip>   // setprecision

double monthly_savings_future_value(double monthly_saving, double annual_rate = 0.05, int years = 10) {
    double r = annual_rate / 12.0;
    int n = years * 12;
    double factor = (pow(1 + r, n) - 1) / r;
    return monthly_saving * factor;
}
```