# Лабораторна робота №2

## Тема: Інкапсуляція, властивості

**Виконав:**

* Студент: Вартанов Олексій Олександрович
* Група: 622п
* Освітня програма: 121 Інженерія програмного забезпечення
* Викладач: доц. Лучшев П.О.

---

## Мета роботи

* Навчитися використовувати принцип інкапсуляції ООП.
* Створювати i використовувати властивості для забезпечення встановлення коректних значень і зчитування закритих полів класів.
* Використовувати закриті і загальнодоступні методи в класі.

---

## Завдання

На основі отриманого на лекції 2 теоретичного матеріалу скорегувати програму для практичної роботи Lab-1 наступним чином:

1.  Всі поля класу повинні бути інкапсульовані за допомогою модифікатора доступу private.
2.  Для кожного private-поля, яке необхідне для зовнішньої взаємодії, в класі мають бути бути додані відповідні public-властивості properties).
3.  До класу додати хоча б одну автовластивість, для якої передбачите значення за замовчуванням.
4.  До класу додати хоча б одну обчислювальну властивість, яка не буде пов'язана з відповідним private-полем класу і буде використовувати інші властивості та/або методи.
5.  Хоча б одна властивість повинна мати різній рівень доступу для секцій get i set.
6.  У public-методах використати private-методи для приховування деталей реалізації public-методів, що також буде забезпечувати принцип інкапсуляції.
7.  Встановлення та зчитування значень полів об'єктів в основній програмі реалізувати через додані у клас властивості.

### Має меню з пунктами:

* `1` – Додати об'єкт
* `2` – Переглянути всі об'єкти
* `3` – Знайти об'єкт
* `4` – Продемонструвати поведінку
* `5` – Видалити об'єкт
* `0` – Вийти з програми

---

## Опис класу `Gpu`

### Характеристики:

* Назва відеокарти (`string`)
* Частота GPU (`int`)
* Архітектура (`enum GPUArchitecture`)
* Об'єм пам'яті (`int`)
* Розрядність шини (`short`)
* Дата випуску (`DateTime`)
* Ціна на релізі (`decimal`)
* У кошику (`bool`)

### Валідація:

* Назва повинна бути від 5 до 40 символів, складається з латинських літер, цифр та пробілу;
*	Частота GPU повинна бути в межах від 1000 до 4000 МГц;
*	Приймає тільки коректні архітектури з переліку enum;
*	Об'єм пам'яті повинен бути в межах від 1 до 32 Гб;
*	Дата випуску не може бути в майбутньому;
*	Розрядність шини має бути в діапазоні 128-2048 біт.
*	Ціна на релізі має бути більше 0.

### Поведінка:

* Розрахунок, скільки часу пройшло з виходу відеокарти;
* Додавання відеокарти до кошику;
* Видалення відеокарти з кошика.


### Тестування:

Проведено тестування всіх пунктів меню включно з:
* Додаванням корректних і некорректних значень;
*	Пошуком за різними характеристиками;
*	Демонстрацію методів классів;
*	Видалення об'єктів за номером і за характеристикою;
*	Обробкою ситуацій коли об'єкт не знайдено.

###  Висновок:

Під час виконання роботи я навчився:
* Використовувати принцип інкапсуляції;
* Реалізовувати `private` та `public` поля, властивості, методи;
* Використовувати авто- та обчислювальні властивості;
* Користуватися рівнями доступу.

---

## Програма реалізація класу

```csharp
using System.Text.RegularExpressions;

public class GPU
{
    private string _modelName;
    private int _gpuClock;
    private GPUArchitecture _architecture;
    private int _memorySize;
    private DateTime _releaseDate;
    private short _memoryBusWidth;
    private decimal _launchPrice;

    public bool InBasket { get; private set; } = false;

    public string ModelName
    {
        get => _modelName;
        set
        {
            if (string.IsNullOrWhiteSpace(value))
                throw new ArgumentException("Назва моделі не може бути порожньою.");

            if (value.Length < 5 || value.Length > 40)
                throw new ArgumentException("Довжина назви моделі має бути від 5 до 40 символів.");

            if (!Regex.IsMatch(value, @"^[a-zA-Z0-9\s]+$"))
                throw new ArgumentException("Назва моделі може містити лише латинські літери та цифри.");

            _modelName = value;
        }
    }

    public int GpuClock
    {
        get => _gpuClock;
        set
        {
            if (value < 1000 || value > 4000)
                throw new ArgumentException("Частота GPU має бути в діапазоні 1000-4000 МГц.");
            _gpuClock = value;
        }
    }

    public GPUArchitecture Architecture
    {
        get => _architecture;
        set
        {
            if (!Enum.IsDefined(typeof(GPUArchitecture), value))
            {
                throw new ArgumentException("Архітектура не коректна!");
            }
            _architecture = value;
        }
    }

    public int MemorySize
    {
        get => _memorySize;
        set
        {
            if (value < 1 || value > 32)
                throw new ArgumentException("Об'єм пам'яті має бути в діапазоні 1–32 ГБ.");
            _memorySize = value;
        }
    }

    public DateTime ReleaseDate
    {
        get => _releaseDate;
        set
        {
            if (value > DateTime.Now)
                throw new ArgumentException("Дата випуску не може бути у майбутньому.");
            _releaseDate = value;
        }
    }

    public short MemoryBusWidth
    {
        get => _memoryBusWidth;
        set
        {
            if (value < 128 || value > 2048)
                throw new ArgumentException("Розрядність шини має бути в діапазоні 128-2048 біт.");
            _memoryBusWidth = value;
        }
    }

    public decimal LaunchPrice
    {
        get => _launchPrice;
        set
        {
            if (value <= 0)
                throw new ArgumentException("Ціна на релізі має бути більше 0.");
            _launchPrice = value;
        }
    }

    public void PrintInfo()
    {
        Console.WriteLine($"Модель: {ModelName}");
        Console.WriteLine($"GPU Clock: {GpuClock} МГц");
        Console.WriteLine($"Архітектура: {Architecture}");
        Console.WriteLine($"Пам'ять: {MemorySize} ГБ");
        Console.WriteLine($"Розрядність шини: {MemoryBusWidth} біт");
        Console.WriteLine($"Дата випуску: {ReleaseDate.ToShortDateString()}");
        Console.WriteLine($"Ціна на релізі: {LaunchPrice} $");
        if (InBasket) { Console.WriteLine("Відеокарта знаходиться в кошику"); }
        else { Console.WriteLine("Відеокарта не знаходиться в кошику"); }
    }

    
    public int YearsSinceRelease()
    {
        return DateTime.Now.Year - ReleaseDate.Year;
    }

    public void AddToBasket()
    {
        if (!InBasket)
        {
            InBasket = true;
            Console.WriteLine("Відеокарта додана в кошик");
        }
        else
        {
            Console.WriteLine("Відеокарта вже знаходиться в кошику");
        }
    }

    public void DeleteFromBasket()
    {
        if (InBasket)
        {
            InBasket = false;
            Console.WriteLine("Відеокарта видалена з кошика");
        }
        else
        {
            Console.WriteLine("Відеокарти не було в кошику");
        }
    }
} 

```

---

