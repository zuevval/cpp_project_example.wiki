
Сегодня мы кратко обсудим три взаимосвязанные темы, которые помогут вам научиться упаковывать свой код в красивый, грамотно оформленный проект на GitHub.
Это система сборки CMake для языка C++, фреймворк для тестирования Google Test и бесплатный (в определённых пределах) сервис CI/CD GitHub Actions.
Также немного поговорим про Jenkins и другие инструменты, использующиеся в конвейерах CI/CD.
Всё это мы разберём на примере репозитория [cpp_project_example](https://github.com/zuevval/cpp_project_example).

Этот материал - лишь введение, чтобы вы ознакомились с существованием и назначением вышеупомянутых технологий.
В конце концов, я не профессиональный DevOps.

## CMake
Рассмотрим в качестве примера простую утилиту, которая  читает граф из JSON-файла в следующем формате:
*  список вершин
* матрица инциденции
и записывает в выходной текстовый файл в формате списка рёбер.
Пример:
```json
{
    "vertices": ["a", "b", "c"],
    "edges": [
        [0, 1, 0],
        [1, 0, 1],
        [0, 1, 1]
    ]
}
```

| вход (`input.json`)   | граф                                         | выход (`out.txt`) |
| --------------------- | -------------------------------------------- | ----------------- |
| ![[graphExample.png]] | <img src="graphExamplePpoint.png" width=200> | a-b<br>b-c<br>c-c |
Наш проект будет иметь следующую структуру:
* src/
	* graph/
		* Graph.cpp
		* Graph.h
	* io/
		* Reader.cpp
		* Reader.h
		* Writer.cpp
		* Writer.h
	* main.cpp
* .gitignore
* README.md

Чтобы скомпилировать проект компилятором `g++`, нужно исполнить в папке `src` следующую команду:

```bash
mkdir -p ../build  # создаёт папку build (если уже есть, не выдаёт ошибку)
g++ -Wall -Wextra \  # запускает компилятор со включённым выводом предупреждений
 -o ../build/graphConverter \  # выходной бинарный файл
 main.cpp graph/Graph.cpp io/Reader.cpp io/Writer.cpp
```


С ростом размеров проекта это становится ещё сложнее и менее читаемо. Ниже мы посмотрим, как ту же задачу можно выполнить, используя утилиту CMake.
### Базовая структура файла `CMakeLists.txt`
Посмотрим на следующий текст (его впишем в файл `CMakeLists.txt` в директории `src`):
```cmake
cmake_minimum_required(VERSION 3.10)
project(GraphConverter)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_compile_options(-Wall -Wextra)

add_executable(graphConverter
    main.cpp
    graph/Graph.cpp
    io/Reader.cpp
    io/Writer.cpp
)
```
Здесь мы задали
* минимально допустимую версию утилиты для сборки проекта
* имя проекта - `GraphConverter`
* стандарт C++ (C++11)

Также добавили флаги компилятора `Wall` и `Wextra`, которые включают вывод предупреждений (подробнее можно прочитать в [документации](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html)) и, наконец, указали, что нужно собрать исполняемый файл `graphConverter` на основе четырёх файлов исходного кода.

Далее в корневой директории исполним команду:

```bash
cmake -S src -B build
```
которая создаст папку `build` и в ней набор файлов, необходимых для сборки проекта, а затем

```bash
cmake --build build
```
которая соберёт бинарник `graphConverter` в папке `build`.
Теперь его можно запустить:
```bash
cd build
./graphConverter
```

Современные IDE наподобие Visual Studio, CLion и VSCode позволяют "из коробки" или с помощью расширений собирать CMake-проект не в консоли, а графически, через экранные кнопки.

<img src="cmakeExtension.png" width=300>

### Что под капотом

CMake иногда называют системой *мета*сборки.
Почему именно "мета"?
Команда `cmake -S src -B build` произвела файл `build/Makefile`, который является конфигурационным файлом системы сборки `make` (которую мы и запустили неявно второй командой).
Кроме `make`, CMake поддерживает `Ninja` и `FASTBuild`.

Не пытаясь вникнуть в детали сгенерированного кода `Makefile`, посмотрим на то, каким мог бы быть этот файл в минималистичном исполнении:

```makefile
CXX = g++
CXXFLAGS = -Wall -Wextra

.PHONY: all
all:
	mkdir -p ../build
	$(CXX) $(CXXFLAGS) -o ../build/graphConverter \
		main.cpp graph/Graph.cpp io/Reader.cpp io/Writer.cpp
```

Если поместить файл с таким содержанием в `src`, то команда

```shell
make
```

собирает бинарник `graphConverter`, что нам и нужно.

Основная причина, по которой принято использовать именно CMake - кросплатформенность.

### Добавление сторонних библиотек

### Что ещё полезно знать

**TODO** AutoMake, AutoConf

Язык CMake довольно богат - можно задавать переменные, использовать оператор `if` и т.д. 
В проекте может быть несколько файлов `CMakeLists.txt`. 


Для более детального погружения в тему:
* [CMake Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)
* [An Introduction to Modern CMake](https://cliutils.gitlab.io/modern-cmake/README.html)
* StackOverflow: [Why do people hate CMake, and why hasn't a "better CMake" taken its place?](https://stackoverflow.com/beta/discussions/77979031/why-do-people-hate-cmake-and-why-hasnt-a-better-cmake-taken-its-place) (в первую очередь [ответ самого автора](https://stackoverflow.com/beta/discussions/77979031/77979515))

## Google Test



