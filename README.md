# Speak Up — сборка APK

1. Создай на github.com новый репозиторий (Private, пустой).
2. Нажми "uploading an existing file" и загрузи ВСЁ содержимое этой папки
   (включая скрытую папку .github, папку www и файлы package.json, capacitor.config.json).
3. Открой вкладку Actions -> Build APK. Дождись зелёной галочки (5-8 минут).
   Если сборка не запустилась сама: Run workflow.
4. Открой завершённый запуск -> внизу Artifacts -> SpeakUp-apk (zip) -> распакуй.
5. Перенеси app-debug.apk на телефон, разреши установку из неизвестных источников и установи.
6. В приложении: ⚙️ -> вставь бесплатный API-ключ с aistudio.google.com/apikey.
