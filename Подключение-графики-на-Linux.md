Для использования graphics.h на платформе Ubuntu, необходимо скомпилировать и установить libgraph. 

Это реализация графического API turbo c в Linux с использованием SDL.

1) Для начала скачать архив, перейдя по ссылке:
 http://download.savannah.gnu.org/releases/libgraph/libgraph-1.0.2.tar.gz

2) Далее установим build-essential, набрав

sudo apt-get install build-essential

3) Установим некоторые дополнительные пакеты, набрав

sudo apt-get install libsdl-image1.2 libsdl-image1.2-dev guile-1.8 \
  guile-1.8-dev libsdl1.2debian libart-2.0-dev libaudiofile-dev \
  libesd0-dev libdirectfb-dev libdirectfb-extra libfreetype6-dev \
  libxext-dev x11proto-xext-dev libfreetype6 libaa1 libaa1-dev \
  libslang2-dev libasound2 libasound2-dev

4) Теперь извлекаем загруженный libgraph-1.0.2.tar.gz файл.

5) Переходим к извлеченной папке и выполняем следующую команду:

./configure

make

sudo make install

sudo cp /usr/local/lib/libgraph.* /usr/lib


