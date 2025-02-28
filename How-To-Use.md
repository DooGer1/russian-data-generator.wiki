# Russian Data Generator

## Описание

**Russian Data Generator** — это мощная библиотека на Java для генерации случайных данных, соответствующих российскому формату. Она идеально подходит для тестирования, загрузки баз данных и анонимизации информации.

## Возможности

- **Генерация персональных данных** (ФИО, ИНН, СНИЛС, номера телефонов)
- **Генерация адресов** (регион, город, район, улица, индекс, полный адрес)
- **Гибкая настройка количества данных** (метод `.size(n)`, позволяющий генерировать списки данных)
- **Загрузка данных из ресурсов** (файлы в `resources/`)
- **Простая интеграция в проекты на Java**

## Установка

### **Maven**

```xml
<dependency>
    <groupId>io.github.dooger1</groupId>
    <artifactId>russian-data-generator</artifactId>
    <version>1.1.0</version>
</dependency>
```

### **Gradle**

```gradle
dependencies {
    implementation 'io.github.dooger1:russian-data-generator:1.1.0'
}
```

## Как использовать

### **Генерация ФИО**

```java
PersonGenerator generator = new PersonGenerator();
String fullName = generator.generate();
System.out.println(fullName);
```

### **Генерация нескольких ФИО**

```java
List<String> fullNames = new PersonGenerator().size(5);
fullNames.forEach(System.out::println);
```

### **Генерация ИНН**

```java
InnGenerator generator = new InnGenerator();
String inn = generator.generate();
System.out.println(inn);
```

### **Генерация полного адреса**

```java
FullAddressGenerator generator = new FullAddressGenerator();
String address = generator.generate();
System.out.println(address);
```

### **Генерация номера телефона**

```java
PhoneNumberGenerator generator = new PhoneNumberGenerator();
String phone = generator.generate();
System.out.println(phone);
```

## 📦 Структура хранения данных

Файлы данных находятся в `resources/` и загружаются динамически:

- `regions.txt` – список регионов
- `cities.txt` – список городов
- `streets.txt` – список улиц
- `districts.txt` – список районов
- `postal_codes.csv` – соответствие регионов и почтовых индексов

Пример `postal_codes.csv`:

```
Московская область,140
Санкт-Петербург,190
Челябинская область,454
```

Пример загрузки ресурса:

```java
List<String> regions = ResourceLoader.loadList("regions.txt");
```

## Лицензия

Проект распространяется под лицензией **MIT**.

## Контакты

Если у вас есть предложения или найденные ошибки, создавайте **issue** на GitHub:\
🔗 [https://github.com/DooGer1/russian-data-generator/issues](https://github.com/DooGer1/russian-data-generator/issues)

