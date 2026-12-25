<div align="center">

<img src="res/mipmap-xxxhdpi/androidrar_icon.png" width="112" alt="AndroidRar Logo" />

# AndroidRar

**Нативный архиватор и файловый менеджер для Android на Rust и Slint 1.19**

*Быстрый • Лёгкий • ZIP / 7z / TAR.GZ / RAR • AES-256*

<p>
  <img src="https://img.shields.io/badge/Rust-Native-8b5cf6?style=for-the-badge&logo=rust&logoColor=white&labelColor=1a1a2e" alt="Rust" />
  <img src="https://img.shields.io/badge/Slint-1.19-6366f1?style=for-the-badge&labelColor=1a1a2e" alt="Slint 1.19" />
  <img src="https://img.shields.io/badge/Android-API%2024--35-8b5cf6?style=for-the-badge&logo=android&logoColor=a78bfa&labelColor=1a1a2e" alt="Android API 24-35" />
  <img src="https://img.shields.io/badge/Arch-arm64--v8a-6366f1?style=for-the-badge&labelColor=1a1a2e" alt="arm64-v8a" />
</p>

<p>
  <img src="https://img.shields.io/github/last-commit/AlermoTest/AndroidRAR-?style=flat-square&color=8b5cf6&labelColor=1a1a2e" alt="Last commit" />
  <img src="https://img.shields.io/github/stars/AlermoTest/AndroidRAR-?style=flat-square&color=6366f1&labelColor=1a1a2e" alt="Stars" />
  <img src="https://img.shields.io/github/repo-size/AlermoTest/AndroidRAR-?style=flat-square&color=a78bfa&labelColor=1a1a2e" alt="Repo size" />
  <a href="https://t.me/androidrar_dev">
    <img src="https://img.shields.io/badge/Telegram-%40androidrar__dev-8b5cf6?style=flat-square&logo=telegram&logoColor=white&labelColor=1a1a2e" alt="Telegram" />
  </a>
</p>

<p>
  <a href="#возможности">Возможности</a> •
  <a href="#установка-apk">Установка</a> •
  <a href="#технологии">Технологии</a> •
  <a href="#структура-проекта">Структура</a> •
  <a href="#контакты">Контакты</a>
</p>

</div>

---

## О проекте

**AndroidRar** — мобильный архиватор и файловый менеджер с нативным интерфейсом, написанный на **Rust** и **Slint 1.19** (`NativeActivity`). Приложение оформлено в тёмной неоново-фиолетовой палитре (`#0f0f1a` / `#1a1a2e` / `#8b5cf6`), поддерживает работу с архивами, просмотр текста и изображений внутри приложения и автоматическую сборку APK через GitHub Actions.

---

## Возможности

| Категория | Что умеет AndroidRar |
| :--- | :--- |
| **Архивы и шифрование** | Работа с форматами **ZIP**, **7z**, **TAR.GZ**, **RAR** и шифрованием **AES-256** |
| **Файловый менеджер** | Быстрый доступ (**Память**, **Загрузки**, **Доки**, **DCIM**), поиск, фильтры, сортировка, множественный выбор и счётчик объектов |
| **Просмотрщик файлов** | Встроенный предпросмотр текстовых файлов и изображений (**PNG**, **JPEG**, **GIF**, **WebP**, **BMP**, **ICO**) |
| **Интеграция с Android** | Открытие внешних ссылок через **JNI**, адаптивная иконка **RavageLogo** для Android 8+ и оболочек вроде MIUI / HyperOS |
| **Интерфейс** | Минималистичная тёмная тема с фиолетовыми акцентами и логотипом **RavageLogo** |

---

## Установка APK

1. Перейдите во вкладку [**Actions**](https://github.com/AlermoTest/AndroidRAR-/actions) и откройте последнюю успешную сборку.
2. Скачайте архив в разделе **Artifacts** и распакуйте его.
3. Установите файл **`AndroidRar.apk`** (промежуточный файл `AndroidRar-unaligned.apk` — черновик до выравнивания и подписи, его ставить не нужно).
4. При первом запуске выдайте разрешение на доступ к файлам устройства.

> **Совет:** если после обновления иконка на рабочем столе Xiaomi (MIUI / HyperOS) осталась старой из-за кэша лаунчера — удалите предыдущую версию приложения и установите новый `AndroidRar.apk` начисто.

---

## Технологии

| Компонент | Версия / детали |
| :--- | :--- |
| **Язык** | Rust (`aarch64-linux-android` / `arm64-v8a`) |
| **UI-фреймворк** | Slint `1.19` (`ui/app.slint`) |
| **Декодирование графики** | `image 0.25` (`png`, `jpeg`, `gif`, `webp`, `bmp`, `ico`) |
| **Мост Android / Java** | `jni 0.21` |
| **Сборка APK** | `cargo-apk2` (`use_aapt2 = true`) + GitHub Actions |
| **Совместимость** | Android `7.0+` (`min_sdk_version = 24`) — Android `15` (`target_sdk_version = 35`) |

---

## Разрешения

| Разрешение | Назначение |
| :--- | :--- |
| `READ_EXTERNAL_STORAGE` | Чтение файлов на Android 12 и ниже (`max_sdk_version = 32`) |
| `WRITE_EXTERNAL_STORAGE` | Запись и распаковка на Android 10 и ниже (`max_sdk_version = 29`) |
| `MANAGE_EXTERNAL_STORAGE` | Полный доступ к хранилищу и архивам на Android 11+ |

---

## Структура проекта

```text
AndroidRAR-/
├── .github/workflows/   # CI/CD: автосборка release APK на GitHub Actions
├── res/                 # Иконки приложения (legacy PNG + adaptive icon для Android 8+)
├── src/
│   └── lib.rs           # Основная логика, просмотрщик файлов и JNI-вызовы
├── ui/
│   └── app.slint        # Интерфейс Slint, тёмная тема и компонент RavageLogo
├── build.rs             # Компиляция интерфейса Slint
└── Cargo.toml           # Зависимости и метаданные Android (cargo-apk2)
```

---

## Сборка

Проект развивается в связке **Termux + GitHub Actions**: после отправки изменений в ветку `main` сборщик `cargo-apk2` автоматически компилирует release-библиотеку под `aarch64-linux-android`, упаковывает ресурсы из `res/` через `aapt2` и выгружает готовый APK в **Artifacts**.

```bash
git clone [https://github.com/AlermoTest/AndroidRAR-.git](https://github.com/AlermoTest/AndroidRAR-.git)
cd AndroidRAR-
```

---

## Контакты

<div align="center">

Разработчик: **RavageXx**

<a href="https://t.me/androidrar_dev">
  <img src="https://img.shields.io/badge/Telegram-%40androidrar__dev-8b5cf6?style=for-the-badge&logo=telegram&logoColor=white&labelColor=1a1a2e" alt="Telegram @androidrar_dev" />
</a>

<sub>Сделано на Rust + Slint 1.19 специально для Android</sub>

</div>
