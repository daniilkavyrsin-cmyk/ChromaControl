# Chroma Control — ранний прототип

Цель: ручная установка исходного цвета Material You через Shizuku на Android 16.

## Сборка
1. Открой папку проекта в Android Studio (желательно Android Studio с JDK 17).
2. Дождись синхронизации Gradle.
3. Build → Build APK(s).
4. Установи `app/build/outputs/apk/debug/app-debug.apk`.

## Первый запуск
1. Запусти Shizuku.
2. Открой Chroma Control.
3. Нажми «Проверить Shizuku» и выдай разрешение.
4. Выбери цвет и нажми «Применить палитру».
5. Проверь системные акцентные цвета и приложения, поддерживающие Material You.

## Ограничения
- Это исходный прототип, не готовый проверенный APK.
- HyperOS может игнорировать стандартный ключ Android `theme_customization_overlay_packages`.
- Команда `settings put` меняет системную настройку через shell UID; успешное выполнение команды не гарантирует, что Xiaomi System UI применит палитру.
- Первая применённая палитра сохраняет исходное значение в локальных настройках приложения. Кнопка восстановления возвращает его.
- В этом прототипе цвет задаётся HEX/RGB; полноценные сохранённые темы, генератор тональных палитр и отдельные профили светлой/тёмной темы ещё не реализованы.
- `Shizuku.newProcess` оставлен для минимального прототипа; в следующей версии его следует заменить на Shizuku UserService, поскольку API помечен к постепенному удалению.

## Техническая основа
- Shizuku API 13.1.5
- Android `Settings.Secure.THEME_CUSTOMIZATION_OVERLAY_PACKAGES`
- Ключи `android.theme.customization.system_palette` и `android.theme.customization.theme_style`

## Сборка APK прямо с телефона через GitHub
В архив добавлен workflow `.github/workflows/android.yml`.
1. На телефоне открой github.com и создай аккаунт/выполни вход.
2. Создай новый репозиторий (можно Private).
3. Распакуй ZIP на телефоне через файловый менеджер.
4. Загрузи в репозиторий ВСЕ файлы и папки проекта, включая скрытую папку `.github`.
5. Открой вкладку Actions → Build Chroma Control APK → Run workflow (или дождись запуска после push).
6. Когда сборка завершится зелёной галочкой, открой запуск workflow и скачай artifact `ChromaControl-debug-apk`.
7. Распакуй скачанный artifact ZIP и установи `app-debug.apk`.
Если GitHub не показывает workflow, проверь, что `.github/workflows/android.yml` загружен именно по этому пути.
