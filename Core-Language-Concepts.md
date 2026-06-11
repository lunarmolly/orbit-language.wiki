[English](#english) | [Русский](#русский)

# English

## Core Language Concepts

This page describes the concepts shared by all ORBIT diagram types.

While each diagram type may define its own grammar, all ORBIT documents follow the same foundational structure and rules.

---

## Document Structure

An ORBIT document consists of:

1. Optional global documentation
2. Diagram type declaration
3. Model definitions

Example:

```orbit
"""
Customer management database.

Stores users, orders and payments.
"""
diagram database;

table users {
    column id int;
}
```

---

## Global Documentation

A global documentation block describes the entire model.

Unlike comments, documentation is part of the model and may be used by renderers, documentation generators, exporters, and other tools.

A global documentation block must appear immediately before the diagram type declaration.

No empty lines are allowed between the documentation block and the diagram type declaration.

Example:

```orbit
"""
Customer management database.
"""
diagram database;
```

---

## Diagram Type Declaration

Every ORBIT document must declare exactly one diagram type.

The diagram type determines:

* Domain grammar
* Available elements
* Available relationships
* Validation rules

Example:

```orbit
diagram database;
```

Abstract form:

```orbit
diagram <diagram-type>;
```

---

## Elements

Elements are the primary building blocks of a model.

Examples:

* Table
* Class
* Task
* Milestone
* Process
* Stakeholder

The exact element types are defined by each diagram grammar.

Abstract form:

```orbit
<element-type> <identifier> {
    ...
}
```

Example:

```orbit
table users {
    column id int;
}
```

---

## Element Documentation

Elements and attributes may contain documentation blocks.

Documentation blocks are part of the model and may be used by renderers and external tools.

A documentation block must appear immediately before the element or attribute it describes.

No empty lines are allowed between the documentation block and the target declaration.

Example:

```orbit
"""
System users.
"""
table users {

    """
    Unique identifier.
    """
    column id int;

}
```

---

## Attributes

Attributes define properties of an element.

Examples:

* Columns
* Fields
* Parameters
* Metadata
* Configuration values

Abstract form:

```orbit
<attribute-type> <identifier> <value>;
```

Example:

```orbit
column email string;
```

---

## Relationships

Relationships define connections between elements.

Examples:

* References
* Associations
* Dependencies
* Flows
* Transitions

Relationship syntax is defined by each diagram grammar.

Relationships may represent:

* One-to-one
* One-to-many
* Many-to-one
* Many-to-many

or other domain-specific connection types.

Abstract form:

```orbit
<relationship-definition>;
```

Example:

```orbit
ref orders.user_id -> users.id;
```

---

## Comments

Comments are ignored by the model.

Comments do not participate in validation, rendering, documentation generation, or exports.

Example:

```orbit
// Temporary migration table
```

---

## Identifiers

Identifiers uniquely name model elements.

Identifiers should be descriptive and follow a consistent naming convention within a model.

Example:

```orbit
users
customer_orders
payment_history
```

---

## Statements

Simple statements must terminate with a semicolon.

Example:

```orbit
diagram database;

column id int;

ref orders.user_id -> users.id;
```

---

## Abstract Example

```orbit
"""
Model description.
"""
diagram <diagram-type>;

"""
Element description.
"""
<element-type> <identifier> {

    """
    Attribute description.
    """
    <attribute-type> <identifier> <value>;

}

<relationship-definition>;
```

---

## Concrete Example

```orbit
"""
Customer management database.
"""
diagram database;

"""
System users.
"""
table users {

    """
    Unique identifier.
    """
    column id int;

    """
    User email address.
    """
    column email string;

}

ref orders.user_id -> users.id;
```

# Русский

## Базовые концепции языка

На этой странице описаны концепции, общие для всех типов диаграмм ORBIT.

Каждая грамматика может определять собственные конструкции, однако все документы ORBIT подчиняются единому набору базовых правил.

---

## Структура документа

Документ ORBIT состоит из:

1. Необязательной глобальной документации
2. Объявления типа диаграммы
3. Определений модели

Пример:

```orbit
"""
Customer management database.

Stores users, orders and payments.
"""
diagram database;

table users {
    column id int;
}
```

---

## Глобальная документация

Глобальный блок документации описывает модель целиком.

В отличие от комментариев, документация является частью модели и может использоваться рендерерами, генераторами документации, экспортерами и другими инструментами.

Глобальный блок документации должен располагаться непосредственно перед объявлением типа диаграммы.

Между блоком документации и объявлением типа диаграммы не допускаются пустые строки.

Пример:

```orbit
"""
Customer management database.
"""
diagram database;
```

---

## Объявление типа диаграммы

Каждый документ ORBIT обязан объявлять ровно один тип диаграммы.

Тип диаграммы определяет:

* Используемую грамматику
* Доступные элементы
* Доступные связи
* Правила валидации

Пример:

```orbit
diagram database;
```

Абстрактная форма:

```orbit
diagram <diagram-type>;
```

---

## Элементы

Элементы являются основными строительными блоками модели.

Примеры:

* Таблица
* Класс
* Задача
* Веха
* Процесс
* Заинтересованная сторона

Конкретные типы элементов определяются грамматикой диаграммы.

Абстрактная форма:

```orbit
<element-type> <identifier> {
    ...
}
```

---

## Документация элементов

Элементы и атрибуты могут содержать блоки документации.

Блоки документации являются частью модели и могут использоваться рендерерами и внешними инструментами.

Блок документации должен располагаться непосредственно перед элементом или атрибутом, который он описывает.

Между документацией и описываемой конструкцией не допускаются пустые строки.

Пример:

```orbit
"""
System users.
"""
table users {

    """
    Unique identifier.
    """
    column id int;

}
```

---

## Атрибуты

Атрибуты определяют свойства элементов.

Примеры:

* Колонки
* Поля
* Параметры
* Метаданные
* Конфигурация

Абстрактная форма:

```orbit
<attribute-type> <identifier> <value>;
```

---

## Связи

Связи определяют отношения между элементами модели.

Примеры:

* Ссылки
* Ассоциации
* Зависимости
* Потоки
* Переходы

Конкретный синтаксис связей определяется грамматикой соответствующего типа диаграммы.

Связи могут представлять:

* Один к одному
* Один ко многим
* Многие к одному
* Многие ко многим

либо другие виды отношений, характерные для конкретной предметной области.

Абстрактная форма:

```orbit
<relationship-definition>;
```

---

## Комментарии

Комментарии игнорируются моделью.

Комментарии не участвуют в валидации, рендеринге, генерации документации или экспорте.

Пример:

```orbit
// Temporary migration table
```

---

## Идентификаторы

Идентификаторы используются для именования элементов модели.

Имена должны быть понятными и использовать единый стиль в пределах проекта.

Примеры:

```orbit
users
customer_orders
payment_history
```

---

## Инструкции

Простые инструкции должны завершаться символом `;`.

Пример:

```orbit
diagram database;

column id int;

ref orders.user_id -> users.id;
```

---

## Абстрактный пример

```orbit
"""
Model description.
"""
diagram <diagram-type>;

"""
Element description.
"""
<element-type> <identifier> {

    """
    Attribute description.
    """
    <attribute-type> <identifier> <value>;

}

<relationship-definition>;
```

---

## Конкретный пример

```orbit
"""
Customer management database.
"""
diagram database;

"""
System users.
"""
table users {

    """
    Unique identifier.
    """
    column id int;

    """
    User email address.
    """
    column email string;

}

ref orders.user_id -> users.id;
```

