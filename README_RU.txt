ARTURVERSE — инструкция по публикации

1. Распакуй архив ARTURVERSE_SITE.zip.
2. Создай новый публичный или приватный репозиторий на GitHub.
3. Загрузи СОДЕРЖИМОЕ папки ARTURVERSE_SITE в корень репозитория:
   index.html
   assets/
   README_RU.txt
4. Открой Vercel и выбери Add New → Project.
5. Импортируй этот GitHub-репозиторий.
6. Framework Preset: Other.
7. Build Command и Output Directory оставь пустыми (или Output Directory = .).
8. Нажми Deploy.

Важно:
- Главная страница — index.html в корне.
- Three.js загружается с jsDelivr CDN, поэтому для 3D нужен интернет.
- Фотографии находятся в assets/.
- Это статический сайт, сборка не требуется.
- Чтобы обновить сайт, загрузи изменённые файлы в GitHub — Vercel передеплоит автоматически.

На телефоне:
GitHub → репозиторий → Add file → Upload files → выбери index.html и папку assets
(если мобильное приложение не даёт загрузить папку, загрузи файлы из assets по отдельности).
