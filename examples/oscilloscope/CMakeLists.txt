cmake_minimum_required(VERSION 3.16)

set(CMAKE_AUTOMOC ON)

find_package(QT NAMES Qt5 Qt6 REQUIRED COMPONENTS Core)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Gui Widgets)

if(NOT TARGET Qwt::Qwt)
    find_package(Qwt REQUIRED)
endif()

add_executable(oscilloscope WIN32 main.cpp
    Knob.cpp Knob.h
    MainWindow.cpp MainWindow.h
    Plot.cpp Plot.h
    SamplingThread.cpp SamplingThread.h
    SignalData.cpp SignalData.h
    WheelBox.cpp WheelBox.h
)
target_link_libraries(oscilloscope PRIVATE Qt5::Gui Qwt::Qwt)
