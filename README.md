# Домашнее задание к работе 7
## Условие задачи
Определить на какой день недели приходится 1 сентября произвольно
заданного года XXI века.

## 1. Алгоритм и блок-схема
### Алгоритм
1. **Начало**
2.  Ввод года:
- year — год (от 2001 до 2100 включительно)

2. Определение дня недели для 1 сентября заданного года по формуле:

- Для годов XXI века используем формулу:
  
 day_of_week = (year + (year - 1)/4 - (year - 1)/100 + (year - 1)/400) % 7

 где 0 = воскресенье, 1 = понедельник, ..., 6 = суббота

3. Вывод соответствующего названия дня недели с использованием оператора switch
4. **Конец**

   
### Блок-схема
<img width="556" height="1073" alt="image" src="https://github.com/user-attachments/assets/5ae46d5e-e3db-4c4c-aa6a-239cc3fe9256" />


## 2. Реализация программы
#include <stdio.h>
#include < locale.h>
int main()

{
	setlocale(LC_CTYPE, "RUS");
	int year, day;
	printf("Введите год (2001-2100):\n");
	scanf("%d", &year);
	switch (day)
	{
	case 0:
		printf("Воскресенье\n");
		break;
	case 1:
		printf("Понедельник\n");
		break;
	case 2:
		printf("Вторник\n");
		break;
	case 3:
		printf("Среда\n");
		break;
	case 4:
		printf("Четверг\n");
		break;
	case 5:
		printf("Пятница\n");
		break;
	case 6:
		printf("Суббота\n");
		break;
	}
	return 0;
}


## 3. Результаты работы программы
<img width="407" height="75" alt="image" src="https://github.com/user-attachments/assets/ff5af0f1-29c4-4e54-9a07-769308fe64ab" />

