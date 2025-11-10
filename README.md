# Scroll-to-Top Button with Progress Indicator

Профессиональная реализация кнопки "Наверх" с индикатором прогресса прокрутки, созданная на чистом CSS без использования JavaScript. Кнопка визуально отображает прогресс прокрутки страницы через изменение цвета фона и поворот стрелки.

## ✨ Особенности

- 🎨 **Визуальная индикация прогресса** — фон кнопки плавно меняется с белого на желтый по мере прокрутки
- 🔄 **Анимированная стрелка** — стрелка поворачивается из горизонтального положения (→) в вертикальное (↑) при начале прокрутки
- 📱 **Адаптивный дизайн** — специально разработанный прогресс-бар для мобильных устройств внизу экрана, который не конфликтует с десктопной версией
- ♿ **Доступность** — полная поддержка скрин-ридеров и соблюдение принципов доступности
- 🎯 **Без JavaScript** — вся анимация реализована на CSS с использованием Scroll-Driven Animations
- 🎭 **Graceful degradation** — корректная работа в браузерах без поддержки новых CSS-функций

## 🖼️ Демонстрация

### Начальное состояние (верх страницы)
![Начальное состояние кнопки](screenshots/initial-state.png)
*Кнопка в начальном состоянии: белый фон, стрелка указывает вправо*

### Промежуточное состояние (середина страницы)
![Промежуточное состояние кнопки](screenshots/mid-scroll.png)
*Кнопка в процессе прокрутки: фон частично желтый, стрелка указывает вверх*

### Конечное состояние (низ страницы)
![Конечное состояние кнопки](screenshots/full-scroll.png)
*Кнопка в конце прокрутки: полностью желтый фон, стрелка указывает вверх*

## 🚀 Как это работает

### Технологии

Проект использует современные CSS-технологии:

1. **Scroll-Driven Animations** — анимации, привязанные к позиции прокрутки
2. **CSS Custom Properties** — кастомные свойства для управления анимацией
3. **`@property`** — регистрация типизированных CSS-переменных
4. **CSS Gradients** — градиенты для визуализации прогресса

### Принцип работы

1. **Регистрация свойств**: Используя `@property`, мы регистрируем две переменные:
   - `--progress` (тип: `<length-percentage>`) — процент прокрутки (0% - 100%)
   - `--angle` (тип: `<angle>`) — угол поворота стрелки

2. **Анимация**: Создается keyframe-анимация `progress-scroll`, которая:
   - При 0% прокрутки: `--progress: 0%`, `--angle: 0deg` (стрелка вправо)
   - При 2% прокрутки: `--angle: -90deg` (стрелка поворачивается вверх)
   - При 100% прокрутки: `--progress: 100%`, `--angle: -90deg` (стрелка вверх)

3. **Привязка к скроллу**: `animation-timeline: scroll(root)` привязывает анимацию к прокрутке документа

4. **Визуализация**: Градиент использует `--progress` для определения соотношения желтого и белого цветов:
   ```css
   background-image: linear-gradient(
       var(--yellow) 0% var(--progress), 
       var(--white) var(--progress) 100%
   );
   ```

## 📋 Требования

### Поддержка браузеров

- ✅ **Chrome/Edge** (115+) — полная поддержка
- ✅ **Firefox** (110+) — полная поддержка (требует включения флага `layout.css.scroll-driven-animations.enabled`)
- ⚠️ **Safari** — частичная поддержка (fallback на желтый фон)
- ⚠️ **Старые браузеры** — graceful degradation (кнопка работает, но без анимации прогресса)

### CSS-функции

- `animation-timeline: scroll()` — Scroll-Driven Animations
- `@property` — регистрация типизированных CSS-переменных
- `linear-gradient()` — CSS градиенты
- `transform: rotate()` — CSS трансформации

## 📦 Установка

1. Скопируйте файл `up2topbutton.html` в ваш проект
2. Убедитесь, что у вас есть элемент с `id="content"` (или измените `href` в ссылке)
3. Добавьте CSS-стили в ваш проект (можно вынести в отдельный файл)

## 💻 Использование

### Базовая структура HTML

```html
<!-- Ссылка "Наверх" -->
<a href="#content" class="back-to-top">
    <span>Наверх</span>
    <svg width="32" height="32" viewbox="0 0 24 24" aria-hidden="true">
        <path d="M5 12h14"/>
        <path d="m12 5 7 7-7 7"/>
    </svg>
</a>

<!-- Целевой элемент для скролла -->
<main id="content">
    <!-- Ваш контент -->
</main>
```

### Ключевые CSS-компоненты

#### 1. Регистрация свойств

```css
@property --progress {
    syntax: '<length-percentage>';
    inherits: false;
    initial-value: 0%;
}

@property --angle {
    syntax: '<angle>';
    inherits: true;
    initial-value: 0deg;
}
```

#### 2. Анимация

```css
@keyframes progress-scroll {
    0% {
        --progress: 0%;
        --angle: 0deg;
    }
    2% {
        --angle: -90deg;
    }
    100% {
        --progress: 100%;
        --angle: -90deg;
    }
}
```

#### 3. Применение анимации

```css
.back-to-top {
    background-image: linear-gradient(
        var(--yellow) 0% var(--progress), 
        var(--white) var(--progress) 100%
    );
    animation: progress-scroll linear;
    animation-timeline: scroll(root);
}

.back-to-top svg {
    transform: rotate(var(--angle));
}
```

## 🎨 Кастомизация

### Изменение цветов

```css
.back-to-top {
    --yellow: #f5d600;  /* Цвет прогресса */
    --white: #ffffff;   /* Начальный цвет */
    --border-color: #1a1a1a; /* Цвет рамки */
}
```

### Изменение позиции

```css
.back-to-top {
    inset: auto 2rem 2rem auto; /* bottom: 2rem, right: 2rem */
}
```

### Изменение размера

```css
.back-to-top {
    padding: 0.5em;
    border-radius: 0.5em;
}

.back-to-top svg {
    width: 32px;
    height: 32px;
}
```

## 🔧 Fallback для старых браузеров

Для браузеров без поддержки `animation-timeline` предусмотрен fallback:

```css
@supports not (animation-timeline: scroll()) {
    .back-to-top {
        background: var(--yellow);
    }
}
```

## ♿ Доступность

- ✅ Семантическая разметка (`<a>` с `href`)
- ✅ Скрытый текст для скрин-ридеров (визуально скрыт, но доступен)
- ✅ `aria-hidden="true"` для декоративных SVG-элементов
- ✅ Учет `prefers-reduced-motion` для плавной прокрутки

## 📱 Мобильная версия

Для мобильных устройств специально разработан прогресс-бар, который отображается внизу экрана. Он использует ту же технологию Scroll-Driven Animations и синхронизирован с прокруткой страницы.

### Особенности мобильного прогресс-бара

- **Адаптивность**: Автоматически появляется на экранах шириной менее 768px
- **Независимость**: Полностью изолирован от десктопной версии — кнопка и прогресс-бар никогда не отображаются одновременно
- **Единая анимация**: Использует ту же анимацию `progress-scroll`, что и кнопка на десктопе
- **Визуальная согласованность**: Цвет прогресс-бара соответствует цвету кнопки (`--yellow`)

### Реализация

На устройствах с шириной экрана менее 768px кнопка скрывается, а вместо неё отображается прогресс-бар внизу экрана:

```css
/* Мобильные устройства */
@media (max-width: 768px) {
    .back-to-top {
        display: none !important;
    }
    
    .mobile-reading-progress {
        display: block;
    }
}

/* Десктоп */
@media (min-width: 769px) {
    .mobile-reading-progress {
        display: none;
    }
}
```

### Структура HTML

```html
<!-- Кнопка для десктопа -->
<a href="#content" class="back-to-top">
    <span>Наверх</span>
    <svg width="32" height="32" viewbox="0 0 24 24" aria-hidden="true">
        <path d="M5 12h14"/>
        <path d="m12 5 7 7-7 7"/>
    </svg>
</a>

<!-- Прогресс-бар для мобильных устройств -->
<div class="mobile-reading-progress" aria-hidden="true">
    <div class="mobile-reading-progress-bar"></div>
</div>
```

Оба элемента используют одну и ту же CSS-переменную `--progress` и анимацию `progress-scroll`, что гарантирует синхронизацию и отсутствие конфликтов между версиями.

## 📚 Дополнительные ресурсы

- [MDN: Scroll-driven animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations)
- [MDN: @property](https://developer.mozilla.org/en-US/docs/Web/CSS/@property)
- [Can I Use: Scroll-driven animations](https://caniuse.com/css-scroll-driven-animations)

## 📄 Лицензия

Этот проект предоставляется "как есть" для использования в личных и коммерческих проектах.

## 🙏 Благодарности

Вдохновлено дизайном кнопки на [theneedledrop.com](https://theneedledrop.com).

---

**Примечание**: Для работы в Firefox необходимо включить флаг `layout.css.scroll-driven-animations.enabled` в `about:config`.

