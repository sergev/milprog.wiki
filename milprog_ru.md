# Утилита MILPROG #
Утилита MILPROG предназначена для записи программного обеспечения в Flash-память микроконтроллеров Миландр с архитектурой ARM
([1986ВМ91Т](http://milandr.ru/index.php?mact=Products,cntnt01,details,0&cntnt01productid=13&cntnt01returnid=68),
[1986ВМ92УТ](http://milandr.ru/index.php?mact=Products,cntnt01,details,0&cntnt01productid=57&cntnt01returnid=68),
[1986ВМ93У](http://milandr.ru/index.php?mact=Products,cntnt01,details,0&cntnt01productid=58&cntnt01returnid=68)).
В качестве программатора используется [адаптер Olimex ARM-USB-Tiny](http://www.olimex.com/dev/arm-usb-tiny.html).

![arm-usb-tiny.jpg](https://raw.githubusercontent.com/wiki/sergev/milprog/images/arm-usb-tiny.jpg)

# Вызов #

При вызове без параметров утилита MILPROG определяет тип процессора
и flash-памяти, установленных на плате. Например:

```
% milprog
Programmer for Milandr ARM microcontrollers, Version 1.0
Copyright (C) 2010 Serge Vakulenko.
Processor: Milandr 1986BM91T (id 412FC230)
Flash memory: 128 kbytes
```

Запись в flash-память:
```
milprog [-v] file.srec
milprog [-v] file.bin [address]
```

Запись в статическую память:
```
milprog -w [-v] file.sreс
milprog -w [-v] file.bin [address]
```

Чтение памяти в файл:
```
milprog -r file.bin address length
```

Параметры:
  * file.srec - файл с прошивкой в [формате SREC](http://en.wikipedia.org/wiki/SREC_(file_format))
  * file.bin - бинарный файл с прошивкой
  * address - адрес flash-памяти, по умолчанию 0x08000000
  * -v - без записи, только проверка памяти на совпадение
  * -w - запись в статическую память
  * -r - режим чтения

При завершении работы утилита производит аппаратный сброс процессора (сигнал /SYSRST).

Входной файл должен иметь простой бинарный формат, или [SREC](http://en.wikipedia.org/wiki/SREC_(file_format)). Формат SREC предпочтительнее, так как в нём имеется информация об адресах программы. Преобразовать формат ELF или COFF или A.OUT в SREC можно командой objcopy, например:
```
objcopy -O srec firmware.elf firmware.srec
```

# Исходные тексты #
Исходные тексты распространяются на условиях лицензии GPL. Их можно скачать через SVN командой:
```
svn checkout http://milprog.googlecode.com/svn/trunk/ milprog
```

Для сборки под Linux или Mac OS X выполните команду:
```
make
```

Для сборки под Windows требуется установить компилятор MinGW.
Это можно сделать по инструкции:
http://mingw.org/wiki/HOWTO_Install_the_MinGW_GCC_Compiler_Suite.
Либо готовый к употреблению пакет можно скачать здесь:
[mingw51.zip](http://uos-embedded.googlecode.com/files/mingw51.zip).
Распакуйте его в каталог c:\, затем вызывайте c:\Msys\1.0\msys.bat.

После установки MinGW и Msys сборка MILPROG производится вызовом скрипта:
```
compile.bat
```

# Регистры блока отладки #
Краткое описание регистров блока отладки (ARM Debug Interface v5) [приведено на отдельной странице](jtag_ru).
