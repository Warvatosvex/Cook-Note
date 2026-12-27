# CookNote

Книга рецептов с голосовым вводом. Весь интерфейс и логика в `www/index.html`, Android-обёртка на Capacitor 9.

## APK через GitHub
1. Загрузите содержимое этой папки в репозиторий, ветка `main` (вместе со скрытой папкой `.github`).
2. Actions → **Build APK**: сборка стартует сама, либо нажмите **Run workflow**.
3. Откройте завершённый запуск → Artifacts → **CookNote-debug-apk**. Внутри архива лежит `app-debug.apk`.

## APK на компьютере
Нужны Node 24+, JDK 21 и Android SDK 37.

    npm ci
    npm run apk

Файл: `android/app/build/outputs/apk/debug/app-debug.apk`

## Важно
- `android/app/debug.keystore` не удаляйте: благодаря ему новая версия ставится поверх старой без потери рецептов. Это тестовый ключ, для Google Play нужен отдельный.
- Модели распознавания заданы в `PROV` внутри `www/index.html`.
