# Установка и настройка Git

1. Скачать установщик с https://git-scm.com/downloads (раздел Windows), оставить параметры по умолчанию.
2. Проверить: `git --version`.
3. Локальная настройка (внутри репозитория, предпочтительно на общих компьютерах):

```
git config --local user.name "Имя студента"
git config --local user.email "student@example.com"
```

4. Основные команды: `git init -b main`, `git add`, `git commit -m`, `git switch -c`, `git merge`,
   `git log --oneline --graph --all`, `git status`, `git remote add origin <URL>`, `git push -u origin main`.
