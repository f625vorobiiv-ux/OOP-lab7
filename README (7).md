# Лабораторна робота №7 (Варіант 6)

Студент: Воробій В. А.  
Група: ІСТ-21/1

---

## Завдання (Варіант 6)

Згенерувати послідовність цілих випадкових чисел та зберегти їх у масиві. Ініціалізувати контейнер valarray <int> вмістом цього масиву. Обчислити суму, мінімальне та максимальне значення, середнє арифметичне цілих чисел засобами контейнера valarray.

```cpp
#include <iostream>
#include <valarray>
#include <cstdlib>
#include <ctime>
#include <windows.h>

using namespace std;

class Sequence
{
private:
    valarray<int> data;

public:
    // генерує масив і ініціалізує ним valarray
    Sequence(int n, int low, int high)
    {
        int* arr = new int[n];
        for (int i = 0; i < n; i++)
            arr[i] = low + rand() % (high - low + 1);

        data = valarray<int>(arr, n);
        delete[] arr;
    }

    void show() const
    {
        cout << "Послідовність: ";
        for (size_t i = 0; i < data.size(); i++)
            cout << data[i] << " ";
        cout << endl;
    }

    int sum() const { return data.sum(); }
    int minimum() const { return data.min(); }
    int maximum() const { return data.max(); }
    double average() const { return static_cast<double>(data.sum()) / data.size(); }
};

int main()
{
    SetConsoleOutputCP(1251);
    SetConsoleCP(1251);
    srand(static_cast<unsigned>(time(nullptr)));

    int n, low, high;
    cout << "Кількість чисел: ";
    cin >> n;
    cout << "Межі випадкових чисел (мін макс): ";
    cin >> low >> high;

    if (!cin || n <= 0 || n > 1000 || low > high || low < -10000 || high > 10000)
    {
        cout << "Помилка: некоректні вхідні дані" << endl;
        return 1;
    }

    Sequence seq(n, low, high);

    seq.show();
    cout << "Сума = " << seq.sum() << endl;
    cout << "Мінімальне значення = " << seq.minimum() << endl;
    cout << "Максимальне значення = " << seq.maximum() << endl;
    cout << "Середнє арифметичне = " << seq.average() << endl;

    return 0;
}
```

Набір даних 1

```text
Кількість чисел: 10
Межі випадкових чисел (мін макс): 1 100
Послідовність: 18 71 59 7 32 19 44 24 3 37 
Сума = 314
Мінімальне значення = 3
Максимальне значення = 71
Середнє арифметичне = 31.4
```

Набір даних 2

```text
Кількість чисел: 8
Межі випадкових чисел (мін макс): -50 50
Послідовність: -47 38 37 -26 -8 9 33 -14 
Сума = 22
Мінімальне значення = -47
Максимальне значення = 38
Середнє арифметичне = 2.75
```

Висновки
В ході виконання лабораторної роботи було створено консольну програму C++ з використанням контейнера valarray бібліотеки STL для обчислення суми, мінімального, максимального та середнього значень послідовності випадкових чисел
