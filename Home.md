### Описание
Эксперт (*[Experts]*) для среды разработки *[Lazarus IDE]*.

###### Добавляемые функции IDE
При получении фокуса окном *"[Source Editor]"* *поднимает* окно 
*"[Code Explorer]"* на второй план (перемещает окно "*Code Explorer*" по
последовательности Z-Order непосредственно под активное окно "*Source Editor*").

### Пример применения

Допустим, работая дизайненре окна *"[Form Editor]"* и имея расположение окон *(a)*, нажав клавишу **F12**, для перехода в режим редактирования исходного кода формы, получим следующую картинку *(с)*

| *(a)* | *(b)* | *(с)* |
|---|---|---|
|[[IDE_img_A.png]]| **F12** |[[IDE_img_C.png]]|

где:
  
1. окно *"[Source Editor]"* получившее фокус
2. окно *"[Code Explorer]"* автоматически перемещенное (поднятое) на "второй" план.

### Настройка и установка

1. Скопировать исходники в любую удобную директорию `<$someDir>`.
2. Открыть файл `<$someDir>/in0k_lazExt_aBTF_CodeExplorer.lpk` в **Lazarus IDE**.
3. Настроить редактируя файл `<$someDir>/in0k_lazExt_aBTF_CodeExplorer_INI.inc`.
4. Скомпилировать и установить пакет.

[Lazarus IDE]: http://www.lazarus-ide.org/
[Experts]: http://wiki.lazarus.freepascal.org/Extending_the_IDE#Overview
[Form Editor]: http://wiki.freepascal.org/IDE_Window:_Form_Editor
[Code Explorer]: http://wiki.freepascal.org/IDE_Window:_Code_Explorer
[Source Editor]: http://wiki.freepascal.org/IDE_Window:_Source_Editor
