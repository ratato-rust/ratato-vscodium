# Ratato для VSCodium

Плагин для редактора VSCodium / VS Code: подсветка синтаксиса, шаблоны (snippets),
автодополнение и запуск файлов Ratato (`.rat`).

## Установка из готового файла

1. Скачайте `ratato-0.4.5.vsix`.
2. В VSCodium откройте панель расширений → меню «…» → **Install from VSIX…**
   (или в терминале):

   ```
   codium --install-extension ratato-0.4.5.vsix
   ```

3. Перезапустите редактор. Файлы `.rat` получат подсветку и кнопку ▶ для запуска.

## Сборка VSIX

Сборка выполняется без npm и без сети — локальным скриптом:

```
python3 package.py
```

Скрипт читает версию из `package.json` и создаёт `ratato-<версия>.vsix`.

## Что умеет

- Подсветка синтаксиса Ratato (`syntaxes/ratato.json`).
- Шаблоны кода и автодополнение по `Tab` / `Ctrl+Alt+J` (`snippets.json`, `suggest.js`).
- Команда **Ratato: Запустить файл** (кнопка ▶ или `Ctrl+Enter` / `Cmd+Enter`),
  выполняет текущий `.rat` через `rat`.
- Настройка `ratato.executable` — путь к исполняемому файлу `rat`
  (по умолчанию `rat` из `PATH`).

## Структура

| Файл | Назначение |
| --- | --- |
| `package.json` | Манифест расширения |
| `extension.js` | Активация, команда запуска файла |
| `suggest.js` | Автодополнение |
| `language.json` | Настройки языка (комментарии, скобки) |
| `syntaxes/ratato.json` | Грамматика TextMate |
| `snippets.json` | Шаблоны кода |
| `package.py` | Сборка VSIX без npm |
| `ratato-0.4.5.vsix` | Готовый файл для установки |

Плагин работает в режиме ограниченного доверия (`untrustedWorkspaces: supported`).
