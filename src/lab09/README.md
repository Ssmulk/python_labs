# ЛР9 - «База данных» на CSV: CRUD-функции над students.csv и CLI

## Задание A - Хранилище и CRUD (group.py)
Модуль работает с CSV-файлом как с простейшей базой данных студентов. 
- `ensure_storage(path)` создаёт файл с заголовком `fio,birthdate,group,gpa` (и недостающие папки), если его ещё нет
```python
def ensure_storage(path: str | Path) -> None:
    path = Path(path)

    if path.exists():
        return

    path.parent.mkdir(parents=True, exist_ok=True)
    save_students(path, [])
```
- `load_students(path)` читает файл через `csv.DictReader`, каждую строку пропускает через `student_from_dict` (там же `gpa` из строки становится `float`) и поднимает `ValueError` при неверном заголовке, лишних колонках или некорректной строке (в сообщении номер строки файла)
```python

def load_students(path: str | Path) -> list[dict]:
    ensure_storage(path)

    with open(path, encoding="utf-8", newline="") as f:
        reader = csv.DictReader(f)

        if reader.fieldnames is None:
            raise ValueError(f"В файле {path} нет строки-заголовка")

        if tuple(reader.fieldnames) != STUDENT_FIELDS:
            raise ValueError(f"Неверный заголовок в файле {path}")

        students = []
        # строка 1 - заголовок, поэтому данные начинаются со строки 2
        for line_number, row in enumerate(reader, start=2):
            # DictReader кладёт лишние значения строки под ключ None
            if None in row:
                raise ValueError(f"В строке {line_number} файла {path} больше значений, чем колонок")

            try:
                students.append(student_from_dict(row))
            except (ValueError, TypeError) as error:
                raise ValueError(f"Строка {line_number} файла {path}: {error}") from error

    return students
```
- `save_students(path, students)` сначала проверяет все записи и только потом перезаписывает файл через `csv.DictWriter` (так при ошибке данных старый файл не пропадает). 
```python
def save_students(path: str | Path, students: list[dict]) -> None:
    # Валидация записей
    for student in students:
        validate_student(student)

    rows = [
        [student[field] for field in STUDENT_FIELDS]
        for student in students
    ]

    # Используем готовую универсальную функцию записи CSV
    write_csv(rows, path, header=STUDENT_FIELDS)
```

### CRUD
`add_student` (валидирует запись и дописывает в конец),`list_students(path, sort_by=None)` (`sort_by` может быть `None`, `"fio"` или `"gpa"`, иначе `ValueError`), `find_students` (поиск подстроки в ФИО без учёта регистра), `remove_student` (удаляет **все** записи с таким ФИО, возвращает их количество), `update_student(path, fio, **fields)` (обновляет поля **первой** записи с таким ФИО, неизвестное поле - `KeyError`, результат валидируется, возвращает `True`/`False`). Расположен в `src/lab09/group.py`.

## Задание B - CLI (cli_students.py)
Консольная утилита на `argparse` с подкомандами `add`, `list`, `find`, `remove`, `update`. У каждой подкоманды есть общий параметр `--db` с путём к хранилищу (по умолчанию `data/lab09/students.csv`), он пишется **после** названия подкоманды. Список выводится по одной записи на строку через `format_student` из ЛР8. Ошибки валидации и повреждённый файл выводятся понятным текстом в `stderr` с кодом возврата `1`, ошибки аргументов (`--gpa abc`, неизвестная подкоманда) обрабатывает `argparse` (код `2`). Расположен в `src/lab09/cli_students.py`.

``` python
import argparse
import sys

from src.lab08.models import make_student, format_student
from src.lab09.group import add_student, list_students, find_students, remove_student, update_student

DEFAULT_DB = "data/lab09/samples/students.csv"


def add_db_argument(parser: argparse.ArgumentParser) -> None:
    """Добавляет подкоманде общий параметр --db (путь к CSV-хранилищу)."""
    parser.add_argument(
        "--db", default=DEFAULT_DB, help=f"путь к CSV-хранилищу (по умолчанию {DEFAULT_DB})"
    )


def build_parser() -> argparse.ArgumentParser:
    """
    Создаёт парсер с подкомандами add, list, find, remove, update.
    Параметр --db есть у каждой подкоманды и пишется после её названия.
    """
    parser = argparse.ArgumentParser(
        description="Учёт студентов в CSV-файле: добавление, список, поиск, удаление, обновление"
    )
    sub = parser.add_subparsers(dest="command", required=True)

    # add
    p_add = sub.add_parser("add", help="добавить студента", description="Добавляет студента в хранилище.")
    add_db_argument(p_add)
    p_add.add_argument("--fio", required=True, help="ФИО (минимум фамилия и имя)")
    p_add.add_argument("--birthdate", required=True, help="дата рождения в формате YYYY-MM-DD")
    p_add.add_argument("--group", required=True, help="группа, например БИВТ-26-6-5")
    p_add.add_argument("--gpa", type=float, required=True, help="средний балл от 0.0 до 5.0")

    # list
    p_list = sub.add_parser("list", help="показать всех студентов", description="Выводит студентов по одному на строку.")
    add_db_argument(p_list)
    p_list.add_argument("--sort", choices=["fio", "gpa"], help="сортировать по ФИО или по среднему баллу")

    # find
    p_find = sub.add_parser("find", help="найти студентов по части ФИО", description="Ищет подстроку в ФИО без учёта регистра.")
    add_db_argument(p_find)
    p_find.add_argument("--q", required=True, help="подстрока для поиска в ФИО")

    # remove
    p_remove = sub.add_parser("remove", help="удалить студента по ФИО", description="Удаляет все записи с точно таким ФИО.")
    add_db_argument(p_remove)
    p_remove.add_argument("--fio", required=True, help="ФИО студента (точное совпадение)")

    # update
    p_update = sub.add_parser("update", help="обновить данные студента", description="Обновляет указанные поля первой записи с таким ФИО.")
    add_db_argument(p_update)
    p_update.add_argument("--fio", required=True, help="ФИО студента (точное совпадение)")
    p_update.add_argument("--birthdate", help="новая дата рождения YYYY-MM-DD")
    p_update.add_argument("--group", help="новая группа")
    p_update.add_argument("--gpa", type=float, help="новый средний балл")

    return parser


def run_command(parser: argparse.ArgumentParser, args: argparse.Namespace) -> None:
    """Выполняет подкоманду."""
    if args.command == "add":
        student = make_student(args.fio, args.birthdate, args.group, args.gpa)
        add_student(args.db, student)
        print(f"Добавлен: {format_student(student)}")

    elif args.command == "list":
        students = list_students(args.db, args.sort)
        if not students:
            print("Студентов нет.")
        for student in students:
            print(format_student(student))

    elif args.command == "find":
        students = find_students(args.db, args.q)
        if not students:
            print("Ничего не найдено.")
        for student in students:
            print(format_student(student))

    elif args.command == "remove":
        removed = remove_student(args.db, args.fio)
        print(f"Удалено записей: {removed}")

    elif args.command == "update":
        # берём только те поля, которые пользователь действительно указал
        fields = {}
        if args.birthdate is not None:
            fields["birthdate"] = args.birthdate
        if args.group is not None:
            fields["group"] = args.group
        if args.gpa is not None:
            fields["gpa"] = args.gpa

        if not fields:
            parser.error("укажите хотя бы одно поле для обновления: --birthdate, --group или --gpa")

        if update_student(args.db, args.fio, **fields):
            print(f"Обновлено: {args.fio}")
        else:
            print(f"Ошибка: студент не найден: {args.fio}", file=sys.stderr)
            sys.exit(1)


def main() -> None:
    parser = build_parser()
    args = parser.parse_args()

    try:
        run_command(parser, args)
    except (ValueError, TypeError) as error:
        print(f"Ошибка: {error}", file=sys.stderr)
        sys.exit(1)


if __name__ == "__main__":
    main()
```

### Пример работы
![Задание B](../../images/lab09/пример%20команд.png)

---

## Формат хранилища

Файл `data/lab09/students.csv`, кодировка UTF-8, разделитель `,`, первая строка - заголовок:

```csv
fio,birthdate,group,gpa
Иванов Иван,2007-10-10,БИВТ-26-6-1,4.3
Сидорова Анна,2007-03-22,БИВТ-26-6-2,4.7
Кузнецов Дмитрий,2006-12-05,БИВТ-26-6-1,3.8
```

## Обработка ошибок 

Например, GPA, не принадлежащий промежутку от 0.0 до 5.0.

![обработка ошибок](../../images/lab09/oshibka.png)