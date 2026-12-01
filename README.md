# 111
#include <stdio.h>

int main(void) {
    int strok, stolb;

    printf("Введите количество строк: ");
    if (scanf("%d", &strok) != 1 || strok <= 0) {
        printf("Ошибка: количество строк должно быть положительным числом.\n");
        return 1;
    }

    printf("Введите количество столбцов: ");
    if (scanf("%d", &stolb) != 1 || stolb <= 0) {
        printf("Ошибка: количество столбцов должно быть положительным числом.\n");
        return 1;
    }

    char tabl[strok][stolb];

    // Шаг 1. Заполнение таблицы по правилу варианта 2
    // Порядковый номер в алфавите (1..26): (j % 26) + 1
    // Буква: 'A' + ((j % 26) + 1) - 1 = 'A' + (j % 26)
    for (int i = 0; i < strok; i++) {
        for (int j = 0; j < stolb; j++) {
            int nomer_bukvi = (j % 26) + 1; // от 1 до 26 даже при j > 26
            tabl[i][j] = (char)('A' + nomer_bukvi - 1);
        }
    }

    // Шаг 2. Вывод таблицы с индексами строк и столбцов
    printf("\nТаблица букв (тренажёр Цезаря):\n     ");
    for (int j = 0; j < stolb; j++) {
        printf("%3d", j);
    }
    printf("\n");

    for (int i = 0; i < strok; i++) {
        printf("%3d: ", i);
        for (int j = 0; j < stolb; j++) {
            printf("  %c", tabl[i][j]);
        }
        printf("\n");
    }

    // Шаг 3. Отдельные элементы
    printf("\nВыделенные элементы:\n");
    printf("Левый верхний угол [0][0]: %c\n", tabl[0][0]);
    printf("Правый верхний угол [0][%d]: %c\n", stolb - 1, tabl[0][stolb - 1]);
    printf("Левый нижний угол [%d][0]: %c\n", strok - 1, tabl[strok - 1][0]);
    printf("Правый нижний угол [%d][%d]: %c\n", strok - 1, stolb - 1, tabl[strok - 1][stolb - 1]);

    if (strok >= 2) {
        printf("Во второй строке (индекс 1, столбец 0): %c\n", tabl[1][0]);
    } else {
        printf("Второй строки нет (строк меньше 2).\n");
    }

    if (stolb >= 2) {
        printf("В предпоследнем столбце (индекс %d, строка 0): %c\n", stolb - 2, tabl[0][stolb - 2]);
    } else {
        printf("Предпоследнего столбца нет (столбцов меньше 2).\n");
    }

    // Шаг 4. Поиск элементов
    int nuzh_stroka;
    printf("\nВведите индекс строки для поиска минимального элемента (0..%d): ", strok - 1);
    if (scanf("%d", &nuzh_stroka) != 1 || nuzh_stroka < 0 || nuzh_stroka >= strok) {
        printf("Неверный индекс строки.\n");
        return 1;
    }

    char min_v_stroke = tabl[nuzh_stroka][0];
    for (int j = 1; j < stolb; j++) {
        if (tabl[nuzh_stroka][j] < min_v_stroke) {
            min_v_stroke = tabl[nuzh_stroka][j];
        }
    }
    printf("Минимальный элемент в строке %d: %c\n", nuzh_stroka, min_v_stroke);

    int nuzh_stolb;
    printf("Введите индекс столбца для поиска максимального элемента (0..%d): ", stolb - 1);
    if (scanf("%d", &nuzh_stolb) != 1 || nuzh_stolb < 0 || nuzh_stolb >= stolb) {
        printf("Неверный индекс столбца.\n");
        return 1;
    }

    char max_v_stolbce = tabl[0][nuzh_stolb];
    for (int i = 1; i < strok; i++) {
        if (tabl[i][nuzh_stolb] > max_v_stolbce) {
            max_v_stolbce = tabl[i][nuzh_stolb];
        }
    }
    printf("Максимальный элемент в столбце %d: %c\n", nuzh_stolb, max_v_stolbce);

    char iskomaya_bukva;
    printf("Введите заглавную букву (A-Z) для поиска на главной диагонали: ");
    scanf(" %c", &iskomaya_bukva);

    int diag_dlina = (strok < stolb) ? strok : stolb;
    int naydeno = 0;

    for (int k = 0; k < diag_dlina; k++) {
        if (tabl[k][k] == iskomaya_bukva) {
            printf("Буква '%c' найдена на диагонали в позиции [%d][%d].\n", iskomaya_bukva, k, k);
            naydeno = 1;
        }
    }
    if (!naydeno) {
        printf("Буква '%c' на главной диагонали не найдена.\n", iskomaya_bukva);
    }

    return 0;
}



