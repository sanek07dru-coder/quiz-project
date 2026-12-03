# Отчёт по практической работе «Создание теста командой из трёх студентов в Git»

## 1. Тема и цель

**Тема:** командная разработка теста в системе контроля версий Git.
**Цель:** научиться совместно работать с одним репозиторием GitHub: ветки, Pull Requests,
ревью, слияние, разрешение конфликтов.

## 2. Состав команды

| Роль | ФИО | GitHub |
|------|-----|--------|
| Team Lead / Координатор (A) | Дружинин Александр Павлович | @sanek07dru-coder |
| Разработчик (B) | Моисеенко Эдуард Алексеевич | @rywap |
| Тестировщик / QA (C) | Кононов Илья Евгеньевич | @ilka0358 |

## 3. Ссылка на репозиторий

https://github.com/<username-A>/quiz-project

## 4. Распределение задач

- A: репозиторий, структура, README, вопросы 1–2, ревью и merge PR, разрешение конфликта
- B: вопросы 3–4, участие в учебном конфликте, Pull Request
- C: вопросы 5–6, answers.txt, финальная проверка, отчёт

## 5. Хронология работы

1. Создан репозиторий, структура `questions/`, `answers/`, README
2. Созданы ветки feature/q1-q2, feature/q3-q4, feature/q5-q6 и добавлены вопросы
3. Созданы Pull Requests #1–#3, проведено ревью, выполнен merge (порядок A → B → C)
4. Созданы ветки conflict/a и conflict/b, после merge conflict/a возник конфликт в README.md
5. Конфликт разрешён вручную, создан merge commit
6. Финальная проверка, удалены временные файлы .gitkeep, оформлен отчёт, поставлен тег v1.0

## 6. Использованные команды Git

| Команда | Назначение |
|---------|-----------|
| git config --global user.name / user.email | Настройка автора коммитов |
| git clone <url> | Копирование удалённого репозитория на компьютер |
| git status | Состояние рабочей директории |
| git add <файлы> | Добавление изменений в индекс |
| git commit -m "..." | Фиксация изменений |
| git push -u origin <ветка> | Отправка ветки на GitHub и связь с удалённой |
| git pull origin main | Получение и слияние изменений из main |
| git checkout -b <ветка> | Создание новой ветки и переход в неё |
| git branch / git branch -d | Список веток / удаление ветки |
| git merge <ветка> | Слияние веток |
| git log --oneline --graph --all --decorate | История коммитов в виде графа |
| git rm | Удаление файлов из репозитория |
| git tag -a v1.0 -m "..." | Создание тега версии |

## 7. Скриншоты

1. Граф коммитов (`git log --graph`):

```
* a8c155d (HEAD -> main) chore: remove placeholder files
*   fed3489 merge: resolve conflict in README authors section
|\  
| * 16a753e (conflict/b) docs(readme): clarify role of student B
* |   268b37c Merge pull request #4 from student-a/conflict/a
|\ \  
| |/  
|/|   
| * cce94d7 (conflict/a) docs(readme): clarify role of student A
|/  
*   658f48f Merge pull request #3 from student-a/feature/q5-q6
|\  
| * 63fbe1a feat(questions): add q5, q6 and answer key
* |   7a71dbc Merge pull request #2 from student-a/feature/q3-q4
|\ \  
| * | f8b4d41 feat(questions): add q3 and q4 with answers
| |/  
* |   3243b9f Merge pull request #1 from student-a/feature/q1-q2
|\ \  
| |/  
|/|   
| * b6411b2 feat(questions): add q1 and q2 with answers
|/  
* 2e71da2 chore: init project structure and README
* f9a3671 Initial commit
```

2. Список Pull Requests — *вставить скриншот*
3. Момент конфликта (маркеры в README):

```
<<<<<<< HEAD
- Студент A — Team Lead и координатор PR (вопросы 1–2)
=======
- Студент B — разработчик вопросов 3–4
>>>>>>> conflict/b
```

4. Успешный merge — *вставить скриншот*

## 8. Возникшие трудности и их решение

- **Конфликт слияния в README.md** — A и B изменили одну и ту же строку. Решение: открыть файл,
  объединить обе правки, удалить маркеры `<<<<<<<`, `=======`, `>>>>>>>`, выполнить
  `git add` и `git commit`.
- **Ошибка 403 при push** — участник не принял приглашение в Collaborators. Решение: принять
  приглашение на GitHub.
- **Ветка от устаревшего main** — решается командой `git pull origin main` перед `git checkout -b`.

## 9. Выводы

Команда освоила совместную работу в Git: каждый участник работал в своей ветке, изменения
попадали в main только через Pull Requests после ревью. Получен практический опыт разрешения
конфликта слияния. В результате создан тест из 6 вопросов с файлом ответов.
