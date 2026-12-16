# GitHub Actions CI
Навчальний Node.js-проєкт. Workflow запускається після push у main, встановлює залежності, запускає тести, перевіряє синтаксис та зберігає лог збірки як артефакт build-log.

Локальна перевірка: `npm install`, `npm test`, `npm run build`.
Завантажте всі файли (включно з .github) у репозиторій GitHub. У вкладці Actions відкрийте запуск CI Pipeline та завантажте build-log у розділі Artifacts.
