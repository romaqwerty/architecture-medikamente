### Определение конфиденциальных данных, не отраженных во внутренних системах

В рамках анализа AS IS выделены следующие процессы:

- первичная регистрация пациента;
- запись пациента к врачу;
- прием у врача;
- оплата медицинских услуг;
- учет ТМЦ;
- взаимодействие с лабораторией в текущем описании AS IS отдельно не раскрыто, поэтому в разбор не включается.

Для каждого описанного процесса подготовлены диаграммы потоков данных (Data Flow Diagrams).

#### Регистрация пациента

[primary_patient_registration.drawio](primary_patient_registration.drawio)

![primary_patient_registration.png](primary_patient_registration.png)

#### Запись к врачу

[patient_appointment_to_specialist.drawio](patient_appointment_to_specialist.drawio)

![patient_appointment_to_specialist.png](patient_appointment_to_specialist.png)

#### Прием у врача

[patient_admission_and_management.drawio](patient_admission_and_management.drawio)

![patient_admission_and_management.png](patient_admission_and_management.png)

#### Оплата услуг

[medical_services_payment.drawio](medical_services_payment.drawio)

![medical_services_payment.png](medical_services_payment.png)

#### Учет ТМЦ

[materials_and_equipment_accounting.drawio](materials_and_equipment_accounting.drawio)

![materials_and_equipment_accounting.png](materials_and_equipment_accounting.png)

### Аудит мер защиты данных и перечень проблемных зон

По результатам проверки мер информационной безопасности список выявленных проблем вынесен в отдельный файл:

[Проблемные зоны.md](problem_areas.md)

### Возможные улучшения

- Применить подход Privacy by Design: собирать и хранить только те сведения, которые действительно нужны для процесса.
- Разделить данные по доменам: PII, PHI, Finance и Operational.
- Ввести модель доступа RBAC/ABAC, например чтобы врач видел только связанные с ним медицинские карты.
- Добавить шифрование на уровне файлового хранилища.
- Маркировать данные по уровню чувствительности: PII, PHI, Finance, Operational.
- Настроить аудит обращений к данным.

### Категории данных и меры защиты

| Категория   | Примеры                    | Защита                                                    |
|-------------|-----------------------------|------------------------------------------------------------|
| PII         | ФИО, дата рождения, телефон | Шифрование, RBAC/ABAC, тегирование, маскирование, аудит доступа |
| PHI         | Анализы, медицинские карты  | Шифрование, RBAC/ABAC, тегирование, маскирование, аудит доступа |
| Finance     | Чеки, платежи               | Шифрование, RBAC, тегирование, аудит доступа              |
| Operational | Журналы записей             | RBAC, аудит доступа                                       |

В текущей архитектуре AS IS, согласно условию, специализированные инструменты защиты не применяются. Контроль оценивается на основании известных бизнес-процессов и ролей, которые участвуют в работе системы.

### Инструменты и меры

- Шифрование: AES-256 для файлов, TLS для сетевого обмена.
- Криптографическая подпись финансовых документов.
- Маскирование: средствами Excel.
- Тегирование данных: по скрытым атрибутам, именам в Excel, а также по атрибутам и названиям файлов.
- Аудит: журналы доступа.
- RBAC/ABAC: на базе прав доступа к файлам и встроенных механизмов защиты Excel.
