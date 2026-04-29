# TypeScript Config

---

# 🧠 1. Главная идея TS-конфигов

TypeScript в монорепозитории решает 3 задачи:

1. **Изоляция проектов**
2. **Связь между ними (references)**
3. **Контроль сборки и типов**

---

# 📦 2. Базовые уровни конфигов

В нормальном монорепо есть 3 уровня:

```
tsconfig.base.json   ← общие правила
tsconfig.json        ← граф зависимостей (references)
package/tsconfig.json ← конкретный проект
```

---

# ⚙️ 3. compilerOptions — ядро

## 🔹 target

```json
"target": "ESNext"
```

### Зачем:

Во что компилируется JS.

### Почему так:

* современные сборщики (Vite) сами транспилируют
* TS не должен «портить» код

---

## 🔹 module

```json
"module": "ESNext"
```

### Зачем:

Тип модулей (`import/export`)

### Почему:

* Vite / Node ESM работают с ES-модулями
* CommonJS устаревший путь

---

## 🔹 moduleResolution

```json
"moduleResolution": "bundler"
```

### Зачем:

Как TS ищет модули

### Почему именно `bundler`:

* понимает Vite/Webpack поведение
* поддерживает `exports` из package.json
* корректно работает с монорепо

---

## 🔹 strict

```json
"strict": true
```

### Зачем:

Включает ВСЕ строгие проверки

### Почему:

* меньше багов
* лучше автокомплит
* стандарт индустрии

---

## 🔹 baseUrl

```json
"baseUrl": "."
```

### Зачем:

База для алиасов, точка отсчёта, откуда TypeScript начинает искать неотносительные импорты.
Это переключатель режима резолвинга модулей, который говорит TS: "смотри сначала внутрь проекта"
```ts
Без baseUrl:

import { x } from "utils/x"; - не понятно, что это такое

с baseUrl: "сначала поищу внутри проекта от корня"
```
---

## 🔹 paths

```json
"paths": {
  "@repo/shared": ["packages/shared/src"]
}
```

### Зачем:

Алиасы импортов

### Почему:

* не пишем `../../../`
* TS понимает локальные пакеты без сборки

---

# 🔗 4. Project References (самое важное)

## 🔹 references

```json
"references": [
  { "path": "../shared" }
]
```

### Зачем:

Создаёт **граф зависимостей проектов**

### Что происходит:

* TS понимает порядок сборки
* включает инкрементальную компиляцию
* ускоряет build

---

## 🔹 composite

```json
"composite": true
```

### Зачем:

Разрешает использовать проект в references

### Без него:

❌ TS не даст ссылаться на проект

---

# 📤 5. Сборка библиотеки

## 🔹 outDir

```json
"outDir": "dist"
```

### Зачем:

Куда складывается сборка

---

## 🔹 rootDir

```json
"rootDir": "src"
```

### Зачем:

Откуда брать исходники

---

## 🔹 declaration

```json
"declaration": true
```

### Зачем:

Генерация `.d.ts` для уменьшения поверхности кода, с которой работает IDE

```ts
было:
export const sum = (a: number, b: number) => a + b;

стало:
export declare const sum: (a: number, b: number) => number;
```

### Почему:

другие пакеты используют типы,
для них это контракт кода без реализации

Или: "что есть в коде, но не написано как это работает"

---

## 🔹 declarationMap

```json
"declarationMap": true
```

### Зачем:

Навигация в IDE (переход в исходники), позволяет "прыгать" из .d.ts в исходник

---

# 🚀 6. Поведение сборки

## 🔹 incremental (включается через composite)

### Что делает:

* TS сохраняет кэш
* пересобирает только изменения

---

## 🔹 tsc -b

```bash
tsc -b
```

### Что делает:

* читает references
* строит dependency graph
* билдит по порядку

---

# 🧩 7. extends — переиспользование

```json
"extends": "../../tsconfig.base.json"
```

### Зачем:

Не дублировать настройки

### Важно:

* НЕ заменяет references
* только наследует опции

---

# ⚠️ 8. Частые ошибки

## ❌ Думать, что extends = связь проектов

* extends → конфиг
* references → зависимости

---

## ❌ Нет composite

→ нельзя использовать в монорепо

---

## ❌ Нет declaration

→ другие пакеты не видят типы

---

## ❌ Путать paths и npm

paths:

* работает только в TS

npm:

* реально связывает пакеты

---

# 🏗 9. Минимальный правильный сетап

## base

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "baseUrl": ".",
    "paths": {
      "@repo/shared": ["packages/shared/src"]
    }
  }
}
```

---

## shared (библиотека)

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "composite": true,
    "outDir": "dist",
    "rootDir": "src",
    "declaration": true
  }
}
```

---

## web (приложение)

```json
{
  "extends": "../../tsconfig.base.json",
  "references": [
    { "path": "../../packages/shared" }
  ]
}
```

---

## root

```json
{
  "files": [],
  "references": [
    { "path": "./packages/shared" },
    { "path": "./apps/web" }
  ]
}
```

---

# 🎯 10. Модель

* **base config** → правила
* **package config** → поведение
* **references** → архитектура

---

# 🔚 Итог

✔ проекты изолированы
✔ типы работают без сборки
✔ сборка быстрая
✔ легко масштабируется

---