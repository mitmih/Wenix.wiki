## Кратко: сборка winPEx64 происходит в Windows
- [скачать и установить Windows ADK и PE Add-on](https://docs.microsoft.com/en-us/windows-hardware/get-started/adk-install)

- клонировать репозиторий Wenix\`а, напр. на `d:\`

- прочитать в начале скрипта `d:\Wenix\scripts_helpers\Build-WinPE_v2.cmd` комментарии (первые 10+ строк) для общего понимания принципа работы

- запустить скрипт с правами администратора
    - `d:\Wenix\scripts_helpers\Build-WinPE_v2.cmd 1`\
    для сборки winPE "с нуля"
    
    - `d:\Wenix\scripts_helpers\Build-WinPE_v2.cmd 2`\
    для интеграции в `boot.wim` актуальной версии `Wenix`
    
    - `d:\Wenix\scripts_helpers\Build-WinPE_v2.cmd 3`\
    для интеграции в `iso-файл winPE` актуальной версии `Wenix`\
    в `boot.wim` останется прежняя версия

на выходе получается загрузочный iso-образ, из которого:
- можно сделать установочную флешку (напр. ``rufus`ом`` )
    - сетевую - добавив сетевой конфиг в `.\.IT\PE` папку
    - автономную - добавив необходимые файлы install.* в соответсвующие версиям ОС папки