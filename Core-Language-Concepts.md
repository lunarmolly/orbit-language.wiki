[English](#english) | [Русский](#русский)

# English

## Core Language Concepts

This page defines the fundamental concepts shared by all ORBIT diagram types.

While each diagram type provides its own grammar, all ORBIT documents follow the same conceptual structure.

---

### Document

An ORBIT document is a text file that describes a single model.

A document belongs to exactly one diagram type and serves as the source of truth for the model it contains.

---

### Diagram Type Declaration

Every ORBIT document must declare its diagram type.

The diagram type determines:

* Which grammar is used
* Which elements are available
* Which relationships are supported
* Which validation rules apply

A document cannot belong to multiple diagram types simultaneously.

---

### Element

An element is a fundamental building block of a model.

The exact element types depend on the selected diagram type.

Examples include:

* Tables
* Classes
* Tasks
* Milestones
* Processes
* Stakeholders

---

### Relationship

A relationship connects two or more elements within a model.

The available relationship types depend on the selected diagram grammar.

Examples include:

* References
* Dependencies
* Associations
* Transitions
* Flows

---

### Attribute

An attribute stores information about an element or relationship.

Attributes provide additional domain-specific details and metadata.

---

### Identifier

An identifier uniquely names an element within its scope.

Identifiers allow elements to be referenced by relationships and other constructs.

Identifier rules are defined by individual diagram specifications.

---

### Documentation

ORBIT supports documentation as a first-class part of a model.

Documentation may be included in generated representations and is considered part of the model definition.

#### Global Documentation

Global documentation describes the entire model.

It must appear immediately after the diagram type declaration.

Only one global documentation block may exist in a document.

#### Element Documentation

Element documentation describes an element or attribute.

It must appear immediately after the element or attribute it describes.

Documentation blocks are associated with the nearest preceding element or attribute.

Empty lines are not allowed between an element and its documentation block.

---

### Comments

Comments are intended for authors and tooling.

Comments are not part of the model definition.

Comments:

* Do not participate in validation
* Do not appear in generated representations
* Do not affect model semantics

---

### Validation Scope

A document is considered valid when:

* Its syntax is valid
* Its grammar rules are satisfied
* Required information is present
* Relationships are valid
* Constraints are satisfied

Invalid documents must not produce model representations.

# Русский

## Базовые концепции языка

На этой странице определены фундаментальные концепции, общие для всех типов диаграмм ORBIT.

Несмотря на то, что каждый тип диаграммы использует собственную грамматику, все документы ORBIT подчиняются единой концептуальной структуре.

---

### Document

Документ ORBIT представляет собой текстовый файл, описывающий одну модель.

Документ относится ровно к одному типу диаграммы и является источником истины для содержащейся в нём модели.

---

### Diagram Type Declaration

Каждый документ ORBIT обязан объявлять свой тип диаграммы.

Тип диаграммы определяет:

* Используемую грамматику
* Доступные элементы
* Поддерживаемые связи
* Правила валидации

Один документ не может одновременно принадлежать нескольким типам диаграмм.

---

### Element

Элемент является базовым строительным блоком модели.

Конкретный набор элементов зависит от выбранного типа диаграммы.

Примеры:

* Таблицы
* Классы
* Задачи
* Вехи
* Процессы
* Заинтересованные стороны

---

### Relationship

Связь соединяет два или более элемента модели.

Доступные виды связей определяются грамматикой выбранного типа диаграммы.

Примеры:

* Ссылки
* Зависимости
* Ассоциации
* Переходы
* Потоки

---

### Attribute

Атрибут хранит информацию об элементе или связи.

Атрибуты используются для хранения дополнительных данных и метаданных предметной области.

---

### Identifier

Идентификатор представляет собой уникальное имя элемента в пределах его области видимости.

Идентификаторы позволяют ссылаться на элементы из других конструкций модели.

Правила именования определяются спецификацией конкретного типа диаграммы.

---

### Documentation

ORBIT поддерживает документацию как полноценную часть модели.

Документация может использоваться при построении представлений и считается частью определения модели.

#### Global Documentation

Глобальная документация описывает модель целиком.

Она должна располагаться непосредственно после объявления типа диаграммы.

В документе допускается только один блок глобальной документации.

#### Element Documentation

Документация элемента описывает элемент или атрибут.

Она должна располагаться непосредственно после элемента или атрибута, к которому относится.

Блок документации всегда относится к ближайшему предшествующему элементу или атрибуту.

Между элементом и блоком документации не допускаются пустые строки.

---

### Comments

Комментарии предназначены для авторов модели и инструментов разработки.

Комментарии не являются частью модели.

Комментарии:

* Не участвуют в валидации
* Не попадают в представления
* Не влияют на смысл модели

---

### Validation Scope

Документ считается корректным, если:

* Его синтаксис корректен
* Выполнены правила грамматики
* Присутствует обязательная информация
* Корректно определены связи
* Выполнены все ограничения

Некорректные документы не должны использоваться для построения представлений.
