# Лабораторная работа 8
## Задание А
``` python 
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
    except ValueError:
        raise ValueError(f"Неверный формат или несуществующая дата рождения '{birthdate}'. Ожидается YYYY-MM-DD.")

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

    expected = set(STUDENT_FIELDS) # ожидаемые ключи
    actual = set(rec.keys()) # действительные ключи

    # Проверяем ключи, если они не совпадают
    if actual != expected:
        missing = expected - actual 
        extra = actual - expected
        
        details = []
        if missing:
            details.append(f"пропущены {missing}")
        if extra:
            details.append(f"лишние {details}")
            
        raise ValueError(f"Неверный набор полей записи студента: {', '.join(details)}.")

    # Проверяем корректность значений через уже существующий конструктор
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
    """Форматирует запись студента в читаемую строку с инициалами и возрастом."""
    validate_student(rec)
    
    fio_parts = rec["fio"].split()
    surname = fio_parts[0].capitalize()
    initials = "".join(f"{part[0].upper()}." for part in fio_parts[1:])
    
    age = student_age(rec)

    return f"{surname} {initials} ({rec['group']}), {age} лет, GPA {rec['gpa']}"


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


if __name__ == "__main__":
    # 1. Создание корректного студента
    student = make_student("Иванов Иван Иванович", "2007-05-14", "БИВТ-26-6-1", 4.3)
    print("Создан студент:", student)
    
    # 2. Форматирование
    print("Форматирование:", format_student(student))
    
    # 3. Проверка возраста
    print("Возраст:", student_age(student))
    
    # 4. Ошибка валидации
    print("Попытка создать студента с GPA = 7:")
    try:
        make_student("Петров Петр", "2006-01-01", "ИУ-5", 7.0)
    except ValueError as e:
        print(f"Перехвачена ожидаемая ошибка: {e}")
```
**Выполнение программы:**
![Задание А](../../images/lab08/img%20A.png)

Запись — словарь с ровно четырьмя ключами, их перечень хранится в константе `STUDENT_FIELDS`.

**Структура записи `Student`** — словарь с фиксированным набором ключей из `STUDENT_FIELDS`:

| Поле | Тип | Описание |
|---|---|---|
| `fio` | `str` | ФИО, непустая строка |
| `birthdate` | `str` | дата `YYYY-MM-DD`, существует и не в будущем |
| `group` | `str` | группа, например `БИВТ-26-6-1`, непустая строка |
| `gpa` | `float` | средний балл 0...5 (`int` приводится к `float`) |

**Логика функций:**

1. **Вспомогательные функции** (`_check_text`, `_check_birthdate`, `_check_gpa`): проверяют отдельные поля студента. При некорректном значении вызывают `ValueError` с указанием поля и причины ошибки. Общие правила валидации используются в `make_student` и `validate_student`.

2. **`make_student`:** проверяет переданные значения и формирует словарь студента. Строки очищаются от лишних пробелов с помощью `strip()`, а `gpa` преобразуется в `float`. Корректность даты проверяется через `date.fromisoformat`, поэтому несуществующие даты, например `2003-02-30`, отклоняются. Значения типа `bool` для `gpa` запрещены.

3. **`validate_student`:** выполняет проверку уже созданного словаря. Сначала сравнивает набор ключей с `STUDENT_FIELDS` через `set(rec) == set(STUDENT_FIELDS)`, определяя отсутствующие и лишние поля. Затем проверяет значение каждого поля.

4. **`student_age`:** вычисляет возраст студента по разнице между текущим годом и годом рождения. Если день рождения ещё не наступил (`(today.month, today.day) < (b.month, b.day)`), из результата вычитается 1. Параметр `today` позволяет тестировать функцию на заданной дате.

5. **`format_student`:** преобразует данные студента в удобную для чтения строку, например `Иванов И.И. (БИВТ-26-6-1), 19 лет, GPA 4.30`. Имя и отчество сокращаются до инициалов, функция `_years_word` выбирает правильную форму слова «год», а `gpa` отображается с двумя знаками после точки.

6. **`student_to_dict`:** валидирует данные студента и создаёт копию словаря, не возвращая исходный объект.

7. **`student_from_dict`:** извлекает из словаря необходимые поля, игнорируя лишние ключи. Если обязательное поле отсутствует, вызывается `ValueError`. Дальнейшая проверка и преобразование данных выполняются через `make_student`.

8. **Отсутствие классов:** модель студента реализована без использования `class`. Для хранения и обработки данных применяются только словари и функции.

## Задание В 
``` python 
import json
from pathlib import Path

from src.lab04.io_txt_csv import read_text
from src.lab05.json_csv import check_extension
from src.lab08.models import student_from_dict, student_to_dict


def students_to_json(students: list[dict], path: str | Path) -> None:
    """Сохраняет список записей студентов в JSON-файл с предварительной валидацией."""
    check_extension(str(path), ".json")
    
    output_path = Path(path)
    output_path.parent.mkdir(parents=True, exist_ok=True)
    
    # Каждую запись пропускаем через student_to_dict для проверки и создания копии
    validated_list = [student_to_dict(s) for s in students]
    
    with open(output_path, "w", encoding="utf-8") as f:
        json.dump(validated_list, f, ensure_ascii=False, indent=2)


def students_from_json(path: str | Path) -> list[dict]:
    """Загружает список студентов из JSON-файла со строгой валидацией каждой записи.

    Политика обработки битых записей:
    - Строгая (strict): первая же битая запись вызывает ValueError с указанием индекса и причины.
    """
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
            # Десериализация и строгая валидация через модель студента
            student = student_from_dict(item)
            students.append(student)
        except:
            raise ValueError(f"Ошибка в записи под индексом {idx}")

    return students


if __name__ == "__main__":    
    input_file = "data/lab08/students_input.json"
    output_file = "data/lab08/students_output.json"
    bad_file = "data/lab08/students_bad.json"

    # 1. Чтение корректного файла и запись в новый
    print(f"1. Чтение из {input_file} и сохранение в {output_file}:")
    try:
        students_list = students_from_json(input_file)
        print(f"Успешно загружено записей: {len(students_list)}") 
        students_to_json(students_list, output_file)
    except Exception as e:
        print(f"Ошибка: {e}")

    # 2. Проверка строгой валидации на битом файле
    print(f"2. Попытка загрузить файл с ошибками ({bad_file}):")
    try:
        students_from_json(bad_file)
    except ValueError as e:
        print(f"Ошибка: {e}")
```
**Выполение программы**
![Задание В](../../images/lab08/img%20B.png)

