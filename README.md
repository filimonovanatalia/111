# 111
#include <stdio.h>
#include <locale.h>

int check(double x, double y, double r_big, double r_small);
void draw_area(double x_min, double x_max, double y_min, double y_max,
               double step, double r_big, double r_small);
double task1(double x);

int main() {
    setlocale(LC_CTYPE, ".UTF-8");
    int choice = 0;

    while (choice != 4) {
        printf("\n--- МЕНЮ ---\n");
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
            if (check(x, y, 6.0, 3.0) == 1) {
                printf("Точка принадлежит области.\n");
            }
            else {
                printf("Точка НЕ принадлежит области.\n");
            }
            break;
        }
        case 2: {
            printf("\nРисуем фигуру:\n\n");
            draw_area(-6.0, 6.0, 0.0, 6.0, 0.5, 6.0, 3.0);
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

int check(double x, double y, double r_big, double r_small) {
    if (y >= 0 &&
        (x * x + y * y <= r_big * r_big) &&
        !(x >= 0 && (x * x + y * y <= r_small * r_small))) {
        return 1;
    }
    return 0;
}

void draw_area(double x_min, double x_max, double y_min, double y_max,
               double step, double r_big, double r_small) {
    for (double y = y_max; y >= y_min; y -= step) {
        for (double x = x_min; x <= x_max; x += step) {
            if (check(x, y, r_big, r_small)) {
                printf("* ");
            }
            else {
                printf("  ");
            }
        }
        printf("\n");
    }
}

double task1(double x) {
    if (x <= 13) {
        return -x * x * x + 9.0;
    }
    else {
        return -3.0 / (x + 1.0);
    }
}
