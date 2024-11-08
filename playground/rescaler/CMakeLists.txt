cmake_minimum_required(VERSION 3.16)

set(CMAKE_AUTOMOC ON)

find_package(QT NAMES Qt5 Qt6 REQUIRED COMPONENTS Core)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Gui Widgets)

if(NOT TARGET Qwt::Qwt)
    find_package(Qwt REQUIRED)
endif()

add_executable(rescaler WIN32 main.cpp
    MainWindow.cpp MainWindow.h
    Plot.cpp Plot.h
)
target_link_libraries(rescaler PRIVATE Qt5::Gui Qwt::Qwt)
