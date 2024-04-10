<a name="readme-top"></a>  

<div align="center">

  <h1 align="start">ZHEGLOV</h1>

  <p align="center">
    <h3>Приложение для распознавание образа огнестрельного оружия от команды megamen.<h3>
    <br />
  </p>
</div>

**Содержание:**
1. [Проблематика задачи](#title1)
2. [Описание решения](#title2)
3. [Развертка приложения](#title3)
4. [Обновления](#title4)


## <a id="title1">О приложении</a>
Для решения задачи Министерства внутренних дел Российской Федерации
было необходимо **создать приложения для распознавания образа огнестрельного оружия на фотографии и видео**.

## <a id="title2">Краткое описание решения</a>

**Machine Learning**
1. Ансамбль из двух моделей RT-DETR — занимается обнаружением только оружия (модели размечены и обучены на 2 класса — ```short_weapon``` и ```long_weapon```);
2. Ансамбль из YOLO v8 и RT-DETR — занимается обнаружением как оружия, так и разметкой людей (помимо классов ```short_weapon``` и ```long_weapon```, YOLO v8 размечена на 2 дополнительных класса — ```man_with_weapons``` и ```man_without_weapons```);

- По умолчанию, в нашем решении предоставлен **второй вариант** — однако, приложение может быть пересобрано и под разметку исключительно оружия. 

**Frontend:**

*  Flutter - для сборки мультиплатформенного приложения, с возможностью **развития** из десктопного варианта и в мобильную среду разработки;

**Backend:**

*  Django Rest Framework - в качестве внутренней серверной части, для обеспечения быстрого и эффективного взаимодействия ML моделей с приложением;

## <a id="title3">Развертка приложения</a>

<details>
  <summary> <strong><i>Запуск приложения на устройстве с Windows или Linux:</i></strong> </summary>
  
  - Перейдите в аналогичную директорию и запустите приложение.
  
  ```
  ./ZHEGLOV/mmt_app/build/windows/x64/runner/Debug/lomax.exe
  ```
</details> 

<details>
  <summary> <strong><i>Запуск Django Rest Framework-сервера:</i></strong> </summary>
  
  - В Visual Studio Code (Windows) через терминал последовательно выполнить следующие команды:

  ```
  cd drf_zheglov
  python -m venv .venv
  .venv\Scripts\activate
  pip install -r requirements.txt
  ```
  - После установки зависимостей (5-7 минут):
  ```
  python manage.py migrate
  python manage.py runserver
  ```
</details> 

<details>
  <summary> <strong><i>Работа с Flutter приложением в debug режиме:</i></strong> </summary>
  
  - Склонировать репозиторий себе на компьютер;
  ```
  $ git clone -b beta https://github.com/flutter/flutter.git
  ```
  - В конец файла ```~/.bashrc``` добавить 
  ```
  export PATH=<путь к каталогу>/flutter/bin:$PATH
  export ANDROID_HOME=/<путь к каталогу>/android-sdk-linux
  export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
  ```
  - и проверить правильность установки с помощью
  ```
  $ flutter doctor
  ```
  - Запустить ```./mmt_app/lib/main.dart``` в режиме ```Run and Debug```
</details>


## <a id="title4">Обновления</a>

- Версия 1.0.1 - Добавлен функционал обработки изображений;
- Версия 1.0.2 - Переход к Django, аутентификация, регистрация;

<p align="right">(<a href="#readme-top"><i>Вернуться наверх</i></a>)</p>
