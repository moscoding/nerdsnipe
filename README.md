# Nerdsnipe

Скил [Moscow Coding School](https://moscoding.ru/nerdsnipe) для Codex и Claude Code.

Пока агент решает ваши задачи, вы осваиваете язык и приёмы разработчиков. Прямо в рабочих сообщениях он объясняет технические детали, которые обычно оставляет за кадром.

## Как это выглядит

**Вы**

> Почини тёмную тему. Выбираю её, обновляю вкладку и опять всё светлое.

**Агент с Nerdsnipe**

> Переключатель хранит выбор только в памяти страницы. При перезагрузке сайт снова включает светлую тему. Сохраню выбор в `localStorage` — хранилище браузера, откуда сайт прочитает настройку при следующем открытии.

**Следующий запрос**

> Запоминай в `localStorage`, какой вид каталога я выбрал — список или сетку. В следующий раз открывай каталог в этом виде.

Подключайте Nerdsnipe, когда просите агента добавить функцию, найти ошибку или проверить решение. На вопросы вроде «Как работает `localStorage`?» агент отвечает как обычно.

## Установка в Codex

Отправьте в чат Codex эту строку целиком.

```text
$skill-installer Установи скил из https://github.com/moscoding/nerdsnipe/tree/main/skills/nerdsnipe
```

Начните новую задачу с `$nerdsnipe`. Если скил не появился в списке, перезапустите Codex.

```text
$nerdsnipe Сократи число запросов при поиске. Сохрани подсказки по мере ввода.
```

## Установка в Claude Code

Отправьте этот запрос в локальную сессию Claude Code.

```text
Установи для всех проектов скил из https://github.com/moscoding/nerdsnipe в ~/.claude/skills/nerdsnipe/
```

Начните задачу с `/nerdsnipe`. Если команда не появилась в списке, введите `/reload-skills`.

```text
/nerdsnipe Сократи число запросов при поиске. Сохрани подсказки по мере ввода.
```

<details>
<summary>Как установить вручную</summary>

[Скачайте ZIP](https://github.com/moscoding/nerdsnipe/releases/latest/download/nerdsnipe.zip) и распакуйте его. Если каталога для скилов ещё нет, создайте его. Перенесите в него папку `nerdsnipe` из архива.

Проверьте, где лежит файл инструкции.

- В Claude Code — `~/.claude/skills/nerdsnipe/SKILL.md`
- В Codex — `~/.agents/skills/nerdsnipe/SKILL.md`

</details>

## Что внутри

- [SKILL.md](./skills/nerdsnipe/SKILL.md) содержит правила и примеры объяснений для фронтенда, бэкенда и CI/CD.
- [agents/openai.yaml](./skills/nerdsnipe/agents/openai.yaml) задаёт имя и короткое описание в интерфейсе Codex.

Чтобы удалить скил, уберите папку `nerdsnipe` из каталога, куда вы его установили. При установке через `$skill-installer` проверьте также `~/.codex/skills/`.

[Другие примеры](https://moscoding.ru/nerdsnipe#examples) / [Документация Codex](https://developers.openai.com/codex/skills/) / [Документация Claude Code](https://code.claude.com/docs/en/skills)
