Для использования graphics.h на платформе Ubuntu, необходимо скомпилировать и установить libgraph. 

Это реализация графического API turbo c в Linux с использованием SDL.

1) Для начала скачать архив, перейдя по ссылке:
 http://download.savannah.gnu.org/releases/libgraph/libgraph-1.0.2.tar.gz

2) Далее установим build-essential, набрав

sudo apt-get install build-essential

![Install build-essential](https://pp.userapi.com/c824409/v824409472/1403f1/1Aez-wVjNWU.jpg)

3) Установим некоторые дополнительные пакеты, набрав

sudo apt-get install libsdl-image1.2 libsdl-image1.2-dev guile-1.8 \
  guile-1.8-dev libsdl1.2debian libart-2.0-dev libaudiofile-dev \
  libesd0-dev libdirectfb-dev libdirectfb-extra libfreetype6-dev \
  libxext-dev x11proto-xext-dev libfreetype6 libaa1 libaa1-dev \
  libslang2-dev libasound2 libasound2-dev

![Additional Packages](https://pp.userapi.com/c845122/v845122472/57264/sZm1mgxQhro.jpg)

4) Теперь извлекаем загруженный libgraph-1.0.2.tar.gz файл.

5) Переходим к извлеченной папке и выполняем следующую команду:

./configure

![./configure](https://pp.userapi.com/c845122/v845122472/57282/M9JNodUz7nU.jpg)

make

![make](https://pp.userapi.com/c845122/v845122472/5728c/Mf5pdxzJGyU.jpg)

sudo make install

![sudo make install](https://pp.userapi.com/c845122/v845122472/57296/u1nkG9u4jn4.jpg)

sudo cp /usr/local/lib/libgraph.* /usr/lib

![sudo lib](https://pp.userapi.com/c845122/v845122472/572a9/USsWEGsDBpc.jpg)

6) Теперь мы можем использовать #include<graphics.h>на платформе ubuntu

Используйте следующую строку в своей программе:

int gd=DETECT,gm; 

initgraph(&gd,&gm,NULL);

Чтобы скомпилировать его, используйте:

gcc main.c -o main -lgraph

Для запуска типа

./main

Источник информации: 

https://askubuntu.com/questions/525051/how-do-i-use-graphics-h-in-ubuntu

https://www.youtube.com/watch?v=EJJbmujhu8w
