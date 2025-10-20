# 📄 Резюме - Tkinter приложение для отображения профиля

![Python](https://img.shields.io/badge/Python-3.6%2B-blue)
![Tkinter](https://img.shields.io/badge/Tkinter-GUI%20Toolkit-orange)
![Pillow](https://img.shields.io/badge/Pillow-Image%20Processing-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

Десктопное приложение для отображения резюме, разработанное с использованием Tkinter и Pillow для работы с изображениями.

## 🖼️ Предварительный просмотр

![Интерфейс приложения](https://via.placeholder.com/300x400/87CEEB/FFFFFF?text=Tkinter+Resume+App)

## 🚀 Быстрый старт

### Требования

- **Python** 3.6 или выше
- **Pillow** (PIL) - для обработки изображений
- **Tkinter** - встроенная библиотека для GUI (обычно включена в стандартную поставку Python)

### Установка зависимостей

```bash
# Установка Pillow для работы с изображениями
pip install Pillow
```

### Структура проекта

```
resume-app-tkinter/
├── 📁 images/
│   ├── skyblue.png          # Фоновое изображение
│   └── profile_image.png    # Аватар профиля
├── 📄 code_resume_tkinter.py         # Основной файл приложения
└── 📄 README.md            # Документация
```

### Запуск приложения

```bash
python code_resume_tkinter.py
```

## 📚 Используемые библиотеки

### 🏗️ **tkinter** - Основной GUI фреймворк

| Компонент | Назначение | Использование в коде |
|-----------|------------|---------------------|
| `Tk()` | Главное окно приложения | `root = tk.Tk()` |
| `Canvas` | Холст для рисования и размещения элементов | `self.canvas = tk.Canvas()` |
| `Frame` | Контейнер для группировки виджетов | `main_frame = tk.Frame()` |
| `Label` | Отображение текста и изображений | `user_label = tk.Label()` |

### 🎨 **PIL (Pillow)** - Обработка изображений

| Компонент | Назначение | Использование |
|-----------|------------|---------------|
| `Image.open()` | Загрузка изображений | `Image.open(profile_path)` |
| `Image.resize()` | Изменение размера изображения | `resize((100, 100), Image.LANCZOS)` |
| `ImageTk.PhotoImage` | Конвертация для Tkinter | `ImageTk.PhotoImage(profile_img)` |

### 🔧 **Системные библиотеки**

| Библиотека | Назначение | Ключевые функции |
|------------|------------|------------------|
| `os` | Работа с файловой системой | `os.path.join()`, `os.path.dirname()` |

## 💻 Архитектура приложения

### 🎯 Класс `ResumeApp`

#### `__init__(self, root)`
- Инициализация главного окна
- Настройка параметров приложения

```python
def __init__(self, root):
    self.root = root
    self.root.title("Резюме")
    self.root.geometry("300x400")
```

#### `load_images(self)`
- Загрузка и подготовка изображений
- Обработка ошибок файловой системы

```python
def load_images(self):
    script_dir = os.path.dirname(os.path.abspath(__file__))
    images_dir = os.path.join(script_dir, "images")
```

#### `create_widgets(self)`
- Создание и компоновка всех элементов интерфейса
- Использование Canvas для гибкого позиционирования

```python
def create_widgets(self):
    self.canvas = tk.Canvas(self.root, width=300, height=400)
    self.canvas.pack(fill="both", expand=True)
```

## 🎨 Структура интерфейса

### Основные компоненты:

1. **Canvas** - основной холст приложения
2. **Фоновое изображение** - растянуто на верхней части
3. **Фрейм аватара** - контейнер для фотографии профиля
4. **Основной фрейм** - содержит всю текстовую информацию

### Секции информации:

- 👤 **Личная информация** - имя и биография
- 💡 **Навыки** - языки программирования
- 💼 **Опыт работы** - текущая и предыдущая должности

## ✨ Особенности реализации

### 🖼️ **Работа с изображениями**
```python
# Автоматическое определение путей
script_dir = os.path.dirname(os.path.abspath(__file__))
images_dir = os.path.join(script_dir, "images")

# Масштабирование с высоким качеством
profile_img = profile_img.resize((100, 100), Image.LANCZOS)
```

### 🎯 **Гибкое позиционирование**
```python
# Использование Canvas для точного позиционирования
self.canvas.create_window(150, 70, window=ikon_frame, width=100, height=100)
```

### 🎨 **Стилизация элементов**
```python
# Настройка шрифтов и цветов
user_label = tk.Label(main_frame, text="Dungeon Master", 
                     bg="white", fg='black', font=("Times New Roman", 20))
```