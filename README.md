# 111
#include <stdio.h>
#include <locale.h>

#define r_big 6.0
#define r_small 3.0
#define x_min -6.0
#define x_max 6.0
#define y_min 0.0
#define y_max 6.0
#define step 0.5

int check(double x, double y);
int draw_area(char symbol);
double task1(double x);

int main() {
    setlocale(LC_CTYPE, "RUS");
    int choice = 0;

    while (choice != 4) {
        printf("\n МЕНЮ \n");
        printf("1. Проверить принадлежность точки\n");
        printf("2. Нарисовать область\n");
        printf("3. Вычислить функцию\n");
        printf("4. Завершить программу\n");
        printf("Выберите пункт: ");

        if (scanf("%d", &choice) != 1) {
            printf("Ошибка ввода. Введите число от 1 до 4.\n");
            while (getchar() != '\n');
            continue;
        }

        switch (choice) {
        case 1: {
            double x, y;
            printf("Введите координаты x и y: ");
            scanf("%lf %lf", &x, &y);
            if (check(x, y) == 1) {
                printf("Точка принадлежит области.\n");
            }
            else {
                printf("Точка НЕ принадлежит области.\n");
            }
            break;
        }
        case 2: {
            char symbol;
            printf("Введите символ для рисования: ");
            scanf(" %c", &symbol);
            printf("\nРисуем фигуру:\n\n");
            int count = draw_area(symbol);
            printf("\nИспользовано символов: %d\n", count);
            break;
        }
        case 3: {
            double x;
            printf("Введите значение x: ");
            scanf("%lf", &x);
            printf("Результат: %.4f\n", task1(x));
            break;
        }
        case 4: {
            printf("\nПрограмма завершена.\n");
            break;
        }
        default: {
            printf("Неверный пункт меню. Попробуйте снова.\n");
            break;
        }
        }
    }

    return 0;
}

int check(double x, double y) {
    if (y >= 0 &&
        (x * x + y * y <= r_big * r_big) && !(x >= 0 && (x * x + y * y <= r_small * r_small))) {
        return 1;
    }
    return 0;
}

int draw_area(char symbol) {
    int count = 0;

    for (double y = y_max; y >= y_min; y -= step) {
        for (double x = x_min; x <= x_max; x += step) {
            if (check(x, y)) {
                printf("%c ", symbol);
                count++;
            }
            else {
                printf("  ");
            }
        }
        printf("\n");
    }

    return count;
}

double task1(double x) {
    if (x <= 13) {
        return -x * x * x + 9.0;
    }
    else {
        return -3.0 / (x + 1.0);
    }
}


