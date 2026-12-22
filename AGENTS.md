# AGENTS.md — Записати відеоінструкцію з екрана для менеджерів

Завдання DevGuide: https://devguide.com.ua/practice/screen-instruction-video · starter v1.0.0 · категорія: video

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- `steps`: Шість кроків мають номери й відповідають реально доступним кнопкам.
- `cursor`: Курсор, кліки і важливі поля читабельні.
- `privacy`: На екрані лише тестові дані, без реальних акаунтів або сповіщень.
- `timing`: Відео до чотирьох хвилин, без зайвих довгих пауз.
- `captions`: Голос або пояснення читабельні; точні субтитри й таймкоди.
- `replay`: Інша людина зможе повторити кроки в локальній CRM; збережено файл проєкту.

Паспорт: `task.slug` = `screen-instruction-video`, `task.version` = `1.0.0`.
