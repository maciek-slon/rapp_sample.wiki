# Instalacja systemu

## Instalacja pakietów systemowych

## Instalacja ROS

## Instalacja RAPP
### API

```bash
cd
mkdir -p rapp/rapp-api/src
cd rapp/rapp-api/src
git clone -b robot-api https://github.com/rapp-project/rapp-api.git
git clone -b cpp  https://github.com/rapp-project/rapp-robots-api.git
cd ..
source /opt/ros/indigo/setup.bash
catkin init
catkin config --install
catkin build
```

### NAO Robot

NAO jest mobilnym robotem humanoidalnym, dla którego przygotowany został zestaw pakietów interfejsujących go z platformą RAPP. Z punktu widzenia twórcy aplikacji istotny jest fakt, że równocześnie stworzony został zbiór pakietów, które pozwalają testować aplikacje bez posiadania fizycznego robota. Interakcja z robotem następuje poprzez konsolę bądź mikrofon i głośniki podłączone do komputera. Istnieje też możliwość podłączenia kamery (Kinect) i pobierania za jej pomocą obrazu. 

```bash
cd
mkdir -p rapp/rapp-robot-nao/src
cd rapp/rapp-robot-nao/src
git clone https://github.com/rapp-project/rapp-robot-nao.git
cd ..
source ~/rapp/rapp-api/install/setup.bash
catkin init
catkin config --install
catkin build
```

### Sample Apps

W celu usprawnienia pracy i stworzenia bazy do rozwoju własnych aplikacji, przygotowane zostało kilka przykładowych pakietów. Każdy z nich skupia się na innej części API, a więc wizji, nawigacji oraz komunikacji. 

```bash
cd
mkdir -p rapp/rapp-apps/src
cd rapp/rapp-apps/src
git clone https://github.com/maciek-slon/rapp-sample.git
cd ..
source ~/rapp/rapp-api/install/setup.bash
catkin init
catkin config --isolate-install
catkin build
```