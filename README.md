###Lab-01: изучение утилит для разработки проектов
### Tasks: изучение утилит для разработки проектов
1. Ознакомиться со ссылками учебного материала
2. Выполнить инструкцию учебного материала
3. Составить отчет и отправить ссылку личным сообщением в **Slack**

### 1. Настройка переменных окружения

```bash
export GITHUB_USERNAME=vdz9
export GIST_TOKEN=<сохраненный_токен>
alias edit=nano
```
### 2. Настройка переменных окружения
```
mkdir -p ${GITHUB_USERNAME}/workspace
cd ${GITHUB_USERNAME}/workspace
pwd
cd ..
pwd

mkdir -p workspace/tasks/
mkdir -p workspace/projects/
mkdir -p workspace/reports/
cd workspace
```
Результат:
vdz9/workspace/tasks/
vdz9/workspace/projects/
vdz9/workspace/reports/

### 3. Установка Node.js
```
wget https://nodejs.org/dist/v6.11.5/node-v6.11.5-linux-x64.tar.xz
tar -xf node-v6.11.5-linux-x64.tar.xz
rm -rf node-v6.11.5-linux-x64.tar.xz
mv node-v6.11.5-linux-x64 node
```
### 4. Добавление Node.js в PATH
```
ls node/bin
echo ${PATH}
export PATH=${PATH}:`pwd`/node/bin
echo ${PATH}
```
### 5. Создание скрипта активации окружения
```
mkdir scripts
cat > scripts/activate<<EOF
export PATH=\${PATH}:`pwd`/node/bin
EOF
source scripts/activate
```
### 6. Установка утилиты gist
```
gem install gist
```
### 7. Сохраниение токена для gist
```
(umask 0077 && echo ${GIST_TOKEN} > ~/.gist)
```
Результат: токен сохранен с правами 600

### ===HOMEWORK===

### 1. Скачать библиотеку boost с помощью утилиты wget.

```shell
wget hhtps://sourceforge.net/projects/boost/1.69.0/boost_1_69_0.tar.gz
```
Результат: файл успешно сохранен в директорию ~/tasks/lab01

### 2. Разархивировать скаченные файлы в директорию ~/boost_1_69_0
```shell
tar -xzf boost_1_69_0.tar.gz -C ~/la01
```
Результат: создание директория ~/tasks/lab01/boost_1_69_0 с нужным содержимым

### 3. Посчитать количества файлов(без учета вложенных директорий)

```shell 
find ~/lab01/boost_1_69_0 -maxdepth 1 -type f | wc -l
```
Результат: 12

### 4. Посчитать количества файлов (с учетом вложенных директорий)

```shell
find ~/lab01/boost_1_69_0 -type f|wc -l
```
Результат: 8285

### 5. Посчитать количество  файлов *.hpp, *.cpp и остальных

```shell
# Только заголовочные
find ~/lab01/boost_1_69_0 -type f -name "*.hpp" -o -name "*.h" | wc -l

# Только .cpp
find ~/lab01/boost_1_69_0 -type f -name "*.cpp" | wc -l

# Остальные (исключая заголовочные и .cpp)
find ~/lab01/boost_1_69_0 -type f ! -name "*.hpp" ! -name "*.h" ! -name "*.cpp" | wc -l
```
Результат:
hpp: 14912
cpp: 13774
other: 32505

### 6. Найти полный пусть до файла any.hpp внутри библиотеки boost.

```shell
find ~/lab01/boost_1_69_0 -name "any.hpp" -type f
```
Результат: boost_1_69_0/boost/any.hpp

### 7. Вывести в консоль все файлы, где упоминается последовательность boost::asio

```shell 
# Команда ввыводит количество файлов
rep -r "boost::asio" ~/lab01/boost_1_69_0 --include="*.hpp" --include="*.cpp" --include="*.h" | wc -l
```
Результат:11550

### 8. Скомпилировать Boost
```shell
cd ~/lab01/boost_1_69_0
./bootstrap.sh
./b2 -j$(nproc) stage
```
Результат:
создание директория stage/lib/
компилирование статистических библиотек (*.a)

### 9. Перенести статистические библиотеки в директорию ~/boost-libs

```shell
mkdir -p ~/boost/libs
mv ~/boost_1_69_0/stage/lib/*.a ~/boost-libs/
```

### 10. Подсчитать сколько занимает дискового пространства каждый файл в этой директории.

```shell
# Команда выводит общий вес всех файлов
du -sb ~/lab01/boost-libs
```
Результат: 30734134 байт

### 11. Найти топ10 самых "тяжёлых".

```shell
ls -ls ~/lab01/boost-libs/ |head -11
```
Результат:
1. libboost_wave.a
2. libboost_regex.a
3. libboost_math_tr1.a
4. libboost_math_tr1l.a
5. libboost_math_tr1f.a
6. libboost_test_exec_monitor.a
7. libboost_unit_test_framework.a
8. libboost_locale.a
9. libboost_program_options.a
10. libboost_serialization.a
