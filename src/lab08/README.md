## Лабораторная работа 8

### Задание А
```python
from datetime import date

STUDENT_FIELDS = ("fio", "birthdate", "group", "gpa")


def make_student(fio: str, birthdate: str, group: str, gpa: float | int) -> dict:
    """Конструктор студента: проверяет входные данные и возвращает словарь-запись."""
    if not isinstance(fio, str) or not fio.strip():
        raise ValueError("ФИО должно быть непустой строкой.")

    if not isinstance(group, str) or not group.strip():
        raise ValueError("Группа должна быть непустой строкой.")

    fio_parts = fio.split()
    if len(fio_parts) < 2:
        raise ValueError("ФИО должно содержать как минимум фамилию и имя.")

    try:
        b_date = date.fromisoformat(birthdate)
    except (ValueError, TypeError):
        raise ValueError(f"поле birthdate: '{birthdate}' не является датой формата YYYY-MM-DD")

    if b_date > date.today():
        raise ValueError("Дата рождения не может быть в будущем.")

    if isinstance(gpa, bool) or not isinstance(gpa, (int, float)):
        raise TypeError("GPA должен быть числом (float или int).")

    gpa_float = float(gpa)
    if not (0.0 <= gpa_float <= 5.0):
        raise ValueError("GPA должен принадлежать промежутку от 0.0 до 5.0")

    return {
        "fio": fio.strip(),
        "birthdate": birthdate.strip(),
        "group": group.strip(),
        "gpa": round(gpa_float, 2)
    }


def validate_student(rec: dict) -> None:
    """Проверяет готовый словарь-запись на соответствие структуре и правилам валидации."""
    if not isinstance(rec, dict):
        raise ValueError("Запись студента должна быть словарём.")

    expected = set(STUDENT_FIELDS)
    actual = set(rec.keys())

    if actual != expected:
        missing = expected - actual
        extra = actual - expected

        details = []
        if missing:
            details.append(f"пропущены {missing}")
        if extra:
            details.append(f"лишние {extra}")

        raise ValueError(f"Неверный набор полей записи студента: {', '.join(details)}.")

    make_student(rec["fio"], rec["birthdate"], rec["group"], rec["gpa"])


def student_age(rec: dict, today: date | None = None) -> int:
    """Вычисляет полных лет студента на дату today (по умолчанию сегодня)."""
    validate_student(rec)
    b_date = date.fromisoformat(rec["birthdate"])
    ref_date = today or date.today()

    if b_date > ref_date:
        raise ValueError("Дата рождения позже целевой даты.")

    age = ref_date.year - b_date.year
    if (ref_date.month, ref_date.day) < (b_date.month, b_date.day):
        age -= 1
    return age


def format_student(rec: dict) -> str:
    """Форматирует запись студента в читаемую строку."""
    validate_student(rec)

    fio_parts = rec["fio"].split()
    surname = fio_parts[0].capitalize()
    initials = "".join(f"{part[0].upper()}." for part in fio_parts[1:])

    age = student_age(rec)

    if 11 <= age % 100 <= 14:
        years_word = "лет"
    elif age % 10 == 1:
        years_word = "год"
    elif age % 10 in (2, 3, 4):
        years_word = "года"
    else:
        years_word = "лет"

    return f"{surname} {initials} ({rec['group']}), {age} {years_word}, GPA {rec['gpa']:.2f}"


def student_to_dict(rec: dict) -> dict:
    """Возвращает копию записи для сериализации."""
    validate_student(rec)
    return dict(rec)


def student_from_dict(d: dict) -> dict:
    """Десериализует словарь, приводит типы и проверяет запись через валидацию."""
    if not isinstance(d, dict):
        raise ValueError("Ожидался словарь для десериализации студента.")

    fio = d.get("fio")
    birthdate = d.get("birthdate")
    group = d.get("group")
    gpa = d.get("gpa")

    if gpa is not None and not isinstance(gpa, bool):
        try:
            gpa = float(gpa)
        except (ValueError, TypeError):
            pass

    rec = {
        "fio": fio,
        "birthdate": birthdate,
        "group": group,
        "gpa": gpa
    }

    validate_student(rec)
    return rec
```

**Структура записи `Student`** — словарь с фиксированным набором ключей, заданным в `STUDENT_FIELDS`:

| Поле | Тип | Описание |
|---|---|---|
| `fio` | `str` | ФИО, непустая строка, минимум фамилия и имя |
| `birthdate` | `str` | Дата `YYYY-MM-DD`, существует и не находится в будущем |
| `group` | `str` | Группа, например `БИВТ-26-6-1`, непустая строка |
| `gpa` | `float` | Средний балл от 0 до 5 (`int` приводится к `float`) |

**Логика функций:**

1. **`make_student`:** проверяет все переданные значения и формирует словарь студента. ФИО должно содержать минимум два слова, а группа не должна быть пустой. Строки очищаются с помощью `strip()`. Дата проверяется через `date.fromisoformat()`, поэтому несуществующие даты отклоняются. GPA преобразуется в `float` и округляется до двух знаков. Значения типа `bool` не допускаются.

2. **`validate_student`:** проверяет готовую запись студента. С помощью множеств сравнивает фактические ключи словаря с `STUDENT_FIELDS`. При несовпадении определяет отсутствующие и лишние поля. Для проверки значений используется уже существующая функция `make_student`, что позволяет избежать повторения кода.

3. **`student_age`:** вычисляет количество полных лет студента. Из текущего года вычитается год рождения. Если день рождения ещё не наступил, результат уменьшается на единицу. Параметр `today` позволяет рассчитывать возраст на фиксированную дату.

4. **`format_student`:** формирует строку вида `Сидоров П.О. (БИВТ-26-6-1), 19 лет, GPA 4.00`. Фамилия начинается с заглавной буквы, остальные части ФИО сокращаются до инициалов. В зависимости от возраста выбирается правильная форма слова «год», «года» или «лет». GPA выводится с двумя знаками после точки через `:.2f`.

5. **`student_to_dict`:** проверяет корректность записи и возвращает её копию с помощью `dict(rec)`, а не исходный объект.

6. **`student_from_dict`:** получает необходимые поля из словаря через `get()`, преобразует GPA в `float`, если это возможно, и проверяет сформированную запись через `validate_student`. Лишние ключи исходного словаря игнорируются.

7. **Нет `class`:** модель студента реализована только с использованием словарей и функций.

### Задание В


```python
import json
from pathlib import Path

from src.lab04.io_txt_csv import read_text
from src.lab05.json_csv import check_extension
from src.lab08.models import student_from_dict, student_to_dict, format_student


def students_to_json(students: list[dict], path: str | Path) -> None:
    """Сохраняет список записей студентов в JSON-файл с предварительной валидацией."""
    check_extension(str(path), ".json")

    output_path = Path(path)
    output_path.parent.mkdir(parents=True, exist_ok=True)

    validated_list = [student_to_dict(s) for s in students]

    with open(output_path, "w", encoding="utf-8") as f:
        json.dump(validated_list, f, ensure_ascii=False, indent=2)


def students_from_json(path: str | Path) -> list[dict]:
    """Загружает список студентов из JSON-файла со строгой валидацией каждой записи."""
    check_extension(str(path), ".json")

    text = read_text(path)

    if text.strip() == "":
        raise ValueError(f"Файл пуст: {path}")

    try:
        data = json.loads(text)
    except json.JSONDecodeError:
        raise ValueError(f"Некорректный формат JSON в файле {path}")

    if not isinstance(data, list):
        raise ValueError("Содержимое JSON-файла должно быть списком.")

    students = []

    for idx, item in enumerate(data):
        try:
            student = student_from_dict(item)
            students.append(student)
        except:
            raise ValueError(f"Ошибка в записи под индексом {idx}")

    return students
```

**Логика функций:**

1. **`students_to_json`:** проверяет расширение выходного файла с помощью `check_extension`. Каждая запись проходит валидацию через `student_to_dict`, после чего список сохраняется в JSON-файл. Параметр `ensure_ascii=False` позволяет сохранять кириллицу в читаемом виде, а `indent=2` добавляет отступы. Если необходимая директория отсутствует, она создаётся автоматически.

2. **`students_from_json`:** проверяет расширение файла и считывает его содержимое через `read_text`. Выполняет проверку на пустой файл, корректность JSON и наличие списка записей. Каждый элемент списка передаётся в `student_from_dict` для десериализации и валидации.

3. **Политика битых записей:** выбрана строгая политика (`strict`). При обнаружении первой некорректной записи загрузка прекращается и вызывается `ValueError` с указанием её индекса. Для получения индекса используется `enumerate()`. Нумерация начинается с нуля. Частичная загрузка записей не предусмотрена.

4. **Повторное использование кода:** для чтения файлов используется функция `read_text` из ЛР4, а для проверки расширения — `check_extension` из ЛР5.

## Запуск:

```bash
python -m src.lab08.models
```

### **Вывод в консоль:**

### models:

![Результат работы models.py](../../images/lab08/models.png)


Вывод `18 19` демонстрирует корректное вычисление возраста до и после дня рождения. Возраст в форматированной строке зависит от текущей даты.


### serialize:


**До преобразования (`data/lab08/students_input.json`):**

```json
[
  {
    "fio": "Иванов Иван Иванович",
    "birthdate": "2007-05-14",
    "group": "БИВТ-26-6-1",
    "gpa": 4.3
  },
  {
    "fio": "Петрова Анна Сергеевна",
    "birthdate": "2006-11-02",
    "group": "БИВТ-26-6-2",
    "gpa": 3.75
  },
  {
    "fio": "Сидоров Пётр Олегович",
    "birthdate": "2007-09-20",
    "group": "БИВТ-26-6-1",
    "gpa": 5
  },
  {
    "fio": "Козлова Мария Андреевна",
    "birthdate": "2005-02-28",
    "group": "БИВТ-26-6-3",
    "gpa": 4.0
  }
]
```

**Запуск:**

```bash
python -m src.lab08.serialize
```

**Вывод в консоль**

![Результат работы serialize.py](../../images/lab08/serialize.png)


**После преобразования (`data/lab08/students_output.json`):**

```json
[
  {
    "fio": "Иванов Иван Иванович",
    "birthdate": "2007-05-14",
    "group": "БИВТ-26-6-1",
    "gpa": 4.3
  },
  {
    "fio": "Петрова Анна Сергеевна",
    "birthdate": "2006-11-02",
    "group": "БИВТ-26-6-2",
    "gpa": 3.75
  },
  {
    "fio": "Сидоров Пётр Олегович",
    "birthdate": "2007-09-20",
    "group": "БИВТ-26-6-1",
    "gpa": 5.0
  },
  {
    "fio": "Козлова Мария Андреевна",
    "birthdate": "2005-02-28",
    "group": "БИВТ-26-6-3",
    "gpa": 4.0
  }
]
```

### Файл с некорректными записями (`students_bad.json`)

**Входной файл:**

```json
[
  {
    "fio": "Иванов Иван Иванович",
    "birthdate": "2007-05-14",
    "group": "БИВТ-26-6-1",
    "gpa": 4.3
  },
  {
    "fio": "Смирнов Олег Петрович",
    "birthdate": "2003-02-30",
    "group": "БИВТ-26-6-1",
    "gpa": 4.0
  },
  {
    "fio": "Кузнецова Ольга Ивановна",
    "birthdate": "2006-03-15",
    "group": "БИВТ-26-6-2",
    "gpa": 7
  },
  {
    "fio": "Попов Дмитрий Сергеевич",
    "birthdate": "2006-07-01",
    "gpa": 3.5
  },
  {
    "fio": "   ",
    "birthdate": "2006-01-10",
    "group": "БИВТ-26-6-2",
    "gpa": 3.0
  }
]
```

**Ошибки во входном файле:**

| Индекс записи | Ошибка |
|---|---|
| 0 | Корректная запись |
| 1 | Несуществующая дата рождения `2003-02-30` |
| 2 | GPA выходит за допустимый диапазон |
| 3 | Отсутствует обязательное поле `group` |
| 4 | ФИО содержит только пробелы |

Поскольку используется политика `strict`, программа прекращает загрузку на второй записи. Остальные записи после неё не проверяются.
