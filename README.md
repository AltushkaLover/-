1. Диаграмма вариантов использования (Use Case Diagram)
<img width="1710" height="211" alt="image" src="https://github.com/user-attachments/assets/2da7254c-c829-4602-99cf-de131de3b202" />
Описание диаграммы вариантов использования:
Акторы: Менеджер проекта, Исполнитель, Руководитель отдела, Администратор системы
Основные сценарии: Создание проекта, назначение задач, отслеживание прогресса, генерация отчетов
Связи: Включение (include), расширение (extend), ассоциации между акторами

2. Диаграмма классов (Class Diagram)
<img width="606" height="778" alt="image" src="https://github.com/user-attachments/assets/30c68b30-ba11-4e68-b52d-bd91518d3ffd" />
Описание диаграммы классов:
Класс Project (Проект)
Атрибуты: projectId, title, description, startDate, endDate, status
Методы: createProject(), updateProject(), deleteProject(), getProjectInfo()
Статусы: ACTIVE, COMPLETED, ON_HOLD, CANCELLED
Класс Task (Задача)
Атрибуты: taskId, title, description, priority, status, deadline
Методы: assignTask(), updateStatus(), addComment()
Приоритеты: HIGH, MEDIUM, LOW
Класс Employee (Сотрудник)
Атрибуты: employeeId, firstName, lastName, position, department
Методы: assignToProject(), updateProfile(), getTasks()
Позиции: MANAGER, DEVELOPER, ANALYST, TESTER
Класс Report (Отчет)
Атрибуты: reportId, type, generationDate, content
Методы: generateReport(), exportToPDF(), sendByEmail()
Класс Department (Отдел)
Атрибуты: departmentId, name, managerId
Методы: addEmployee(), removeEmployee(), getProjects()

3. Дополнительная диаграмма последовательности (Sequence Diagram)
<img width="1338" height="750" alt="image" src="https://github.com/user-attachments/assets/4929d4c3-1d26-4ce1-99d2-b7043295ce7c" />
Визуальные элементы и обозначения:
Для Use Case Diagram:
🔵 Акторы - пользователи системы
🟡 Варианты использования - функции системы
🔗 Связи - взаимодействия между элементами
Для Class Diagram:
📦 Классы - сущности системы
🔑 Атрибуты - свойства классов
⚙️ Методы - операции классов
🔗 Ассоциации - связи между классами
🔢 Множественность - количество связей (1, *, 0..1)
Типы связей:
Ассоциация (сплошная линия) - общая связь
Агрегация (ромб на стороне целого) - "часть-целое"
Наследование (стрелка с треугольником) - "является"
Практическое применение диаграмм:
Для разработчиков: Четкое понимание структуры системы
Для тестировщиков: Понимание сценариев использования
Для бизнес-аналитиков: Визуализация бизнес-процессов
Для документации: Наглядное представление архитектуры
Диаграммы созданы с использованием стандарта UML 2.5 и могут быть использованы для:
Проектирования базы данных
Разработки API
Создания технической документации
Обучения новых сотрудников
Планирования тестового покрытия

