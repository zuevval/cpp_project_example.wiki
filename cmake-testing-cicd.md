
Сегодня мы кратко обсудим три взаимосвязанные темы, которые помогут вам научиться упаковывать свой код в красивый, грамотно оформленный проект на GitHub.
Это система сборки CMake для языка C++, фреймворк для тестирования Google Test и бесплатный (в определённых пределах) сервис CI/CD GitHub Actions.
Также немного поговорим про Jenkins и другие инструменты, использующиеся в конвейерах CI/CD.
Всё это мы разберём на примере репозитория [cpp_project_example](https://github.com/zuevval/cpp_project_example).

> [!TIP]
> В репозитории несколько тегов, соответствующим разным местам рассказа.
Склонировав репозиторий к себе на компьютер, можно привести репозиторий в состояние, соответствующее тегу, командой `git checkout <tag name>`, например, `git checkout cmake.minimal`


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


С ростом размеров проекта это становится ещё сложнее и менее читаемо (кроме того, при любом изменении надо заново компилировать все модули, что может быть долго).
Ниже мы посмотрим, как ту же задачу можно выполнить, используя утилиту CMake.
### Базовая структура файла `CMakeLists.txt`
> [!TIP]
> тег в репозитории: `cmake.minimal`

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

> [!TIP]
> тег в репозитории: `cmake.nlohmannJson`

Чтобы читать JSON-файлы, подключим в CMakeLists.txt библиотеку [nlohman json](https://github.com/nlohmann).
Есть несколько способов это сделать; мы воспользуемся модулем CMake, который называется `FetchContent` и позволяет прямо в процессе конфигурации CMake загружать библиотеки с ресурсов наподобие GitHub.

```cmake
include(FetchContent)
FetchContent_Declare(
        nlohmann
        GIT_REPOSITORY  "https://github.com/nlohmann/json"
        GIT_TAG         "develop"
)
FetchContent_MakeAvailable(nlohmann)
```

Здесь мы загрузили библиотеку из репозитория (ветку `develop`), дали ей внутреннее имя `nlohmann`.
Команда `FetchContent_MakeAvailable` запускает CMake в самой библиотеке (а как же, её тоже надо сконфигурировать перед использованием).

После того, как добавили таргет `graphConverter`, следует добавить к нему в компоновщике таргет `nlohmann_json` из библиотеки `nlohmann_json`:

```cmake
target_link_libraries(graphConverter PRIVATE nlohmann_json::nlohmann_json)
```
(библиотека называется именно `nlohmann_json` - это имя проекта в `CMakeLists.txt` библиотеки, а не `nlohmann` - это просто внутреннее имя, которое мы использовали для обозначения библиотеки при работе с модулем `FetchContent`).

Теперь можно использовать библиотеку в коде:

```cpp
#include "nlohmann/json.hpp"
```


### Что ещё полезно знать

Система сборки Make была создана в 1977 году в Bell Labs для того, чтобы в больших и разветвлённых проектах можно было после внесения изменений компилировать только то, что поменялось, а не весь проект.
До этого компиляция производилась обычно с помощью shell-скриптов, написанных под каждый проект; Make позволил отслеживать, какие бинарные файлы следует перекомпилировать при изменении исходного кода, с помощью дерева зависимостей.

Спустя какое-то время активного использования Make программисты поняли, что в Makefile довольно много однообразного, шаблонного кода, который можно не писать заново (или, скорее, копировать) из проекта в проект (и при портировании проекта на другую архитектуру), а генерировать.
В начале девяностых появилась утилита Autoconf для генерации Makefile'ов, которая частично решила эту проблему.
Позже вместе с утилитой Automake они образовали систему GNU Autotools (GNU Build System), которая стала популярной для создания программ на C++, но поддерживает только Linux.

Наконец, в 2000 была выпущена утилита CMake, которая ныне является стандартом для задания конфигураций проектов на C++.
В 2012 году появилась система сборки [Ninja](https://github.com/ninja-build/ninja), призванная заменить Make (она работает быстрее в больших проектах), которая также совместима с CMake.

---

Язык CMake довольно богат - можно задавать переменные, использовать оператор `if` и т.д. 
В проекте может быть несколько файлов `CMakeLists.txt`. 


Для более детального погружения в тему:
* [CMake Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)
* [An Introduction to Modern CMake](https://cliutils.gitlab.io/modern-cmake/README.html)
* StackOverflow: [Why do people hate CMake, and why hasn't a "better CMake" taken its place?](https://stackoverflow.com/beta/discussions/77979031/why-do-people-hate-cmake-and-why-hasnt-a-better-cmake-taken-its-place) (в первую очередь [ответ самого автора](https://stackoverflow.com/beta/discussions/77979031/77979515))

## Google Test

### Немного о тестировании

Считается, что хорошие программы сопровождаются *тестами* - сценариями, которые проверяют правильность работы всего кода или отдельных компонент.
Есть даже подход к проектированию, называемый *test-driven development* (TDD), в котором *сначала* пишутся тесты для модулей и уже *потом* сами модули.
Сценарии, проверяющие работу отдельных функций или методов класса, называют *юнит-тестами* (unit tests), а те, которые проверяют взаимодействие разных модулей (например, общение двух узлов через сетевой протокол) - *интеграционными* (integration tests).

Рассмотрим написание юнит-тестов на C++ с помощью популярной библиотеки Google Test.

### Подключение в CMake-проекте

> [!TIP]
> тег в репозитории: `gtest`

Аналогично библиотеке `json`, будем использовать `FetchContent`:

```cmake
FetchContent_Declare(
        googletest
        GIT_REPOSITORY  "https://github.com/google/googletest"
        GIT_TAG "main"
)
FetchContent_MakeAvailable(googletest)
```

после чего подключим библиотеку GTest в отдельный таргет с тестами:

```cmake
# подключаем CTest - систему управления тестами в CMake
enable_testing()

add_executable(
  graphTest
  # ... необходимые файлы кода
)
target_link_libraries(graphTest GTest::gtest_main)
target_link_libraries(graphTest nlohmann_json::nlohmann_json)

include(GoogleTest)
gtest_discover_tests(graphTest)
```

### Написание простых тестов



**TODO** базовые макросы EXPECT_..., ASSERT_...; запуск из терминала через `ctest` (https://google.github.io/googletest/quickstart-cmake.html);

Большинство современных IDE содержат какой-нибудь UI, позволяющий работать с CTest + Google Test.
Например, так выглядит UI в VSCode (я добавил в проект 4 теста - 1 для класса `Graph`, 2 для `Reader` и 1 для `Writer`):

<img src=testsVscode.png width=400>

### Что ещё полезно знать

Библиотека Google Mock, которая включена в Google Test, позволяет создавать классы, пародирующие определённое поведение (связь с сервером, обращение к базе данных и так далее), что позволяет писать юнит-тесты (а не интеграционные) для функций и классов, которые предполагают общение с "внешним миром". 

Больше информации о Google Test в [документации](https://google.github.io/googletest/).
