#include <stdio.h>

void print_bin(unsigned char val) {
    for (int i = 7; i >= 0; i--) {
        printf("%d", (val >> i) & 1);
    }
}

int main(void) {
    int a = 15, b = 4;

    printf("=== 1. Арифметичні оператори (a = %d, b = %d) ===\n", a, b);
    printf("a + b = %d | a - b = %d | a * b = %d\n", a + b, a - b, a * b);
    printf("a / b = %d | a %% b = %d\n", a / b, a % b);
    printf("Унарний мінус (-a): %d\n", -a);
    printf("Префіксний інкремент (++a): %d\n", ++a);
    printf("Постфіксний декремент (b--): %d (після операції b = %d)\n\n", b--, b);

    printf("=== 2. Оператори порівняння та логічні (a = %d, b = %d) ===\n", a, b);
    printf("a > b: %d | a >= b: %d | a < b: %d | a <= b: %d | a == b: %d | a != b: %d\n",
           a > b, a >= b, a < b, a <= b, a == b, a != b);
    printf("(a > 10) && (b < 5): %d\n", (a > 10) && (b < 5));
    printf("(a < 5) || (b == 3): %d\n", (a < 5) || (b == 3));
    printf("!(a == b): %d\n\n", !(a == b));

    unsigned char x = 12; // 00001100
    unsigned char y = 10; // 00001010

    printf("=== 3. Побітові оператори (у двійковому форматі) ===\n");
    printf("x      = %2u (", x); print_bin(x); printf(")\n");
    printf("y      = %2u (", y); print_bin(y); printf(")\n");
    printf("x & y  = %2u (", (unsigned char)(x & y)); print_bin(x & y); printf(")\n");
    printf("x | y  = %2u (", (unsigned char)(x | y)); print_bin(x | y); printf(")\n");
    printf("x ^ y  = %2u (", (unsigned char)(x ^ y)); print_bin(x ^ y); printf(")\n");
    printf("~x     = %3u (", (unsigned char)(~x)); print_bin(~x); printf(")\n");
    printf("x << 2 = %2u (", (unsigned char)(x << 2)); print_bin(x << 2); printf(")\n");
    printf("x >> 2 = %2u (", (unsigned char)(x >> 2)); print_bin(x >> 2); printf(")\n");

    return 0;
}







#include <stdio.h>

int main(void) {
    int num;
    int *ptr = &num;

    printf("Введіть ціле число: ");
    scanf("%d", &num);

    printf("Адреса змінної в пам'яті (&num / ptr): %p\n", (void *)ptr);
    printf("Значення змінної через вказівник (*ptr): %d\n", *ptr);

    return 0;
}










#include <stdio.h>
#include <math.h>

int main(void) {
    double a, b, c, D, x1, x2;

    printf("Введіть коефіцієнти квадратного рівняння (a, b, c): ");
    scanf("%lf %lf %lf", &a, &b, &c);

    if (a == 0) {
        if (b != 0) {
            printf("Рівняння лінійне. Корінь: x = %.4f\n", -c / b);
        } else {
            printf("Рівняння не має розв'язків або має безліч розв'язків.\n");
        }
    } else {
        D = pow(b, 2) - 4 * a * c;
        printf("Дискримінант D = %.4f\n", D);

        if (D > 0) {
            x1 = (-b - sqrt(D)) / (2 * a);
            x2 = (-b + sqrt(D)) / (2 * a);
            printf("Два дійсні корені: x1 = %.4f, x2 = %.4f\n", x1, x2);
        } else if (D == 0) {
            x1 = -b / (2 * a);
            printf("Один дійсний корінь: x = %.4f\n", x1);
        } else {
            printf("Дійсних коренів немає (D < 0).\n");
        }
    }

    return 0;
}
