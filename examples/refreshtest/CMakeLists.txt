cmake_minimum_required(VERSION 3.16)

set(CMAKE_AUTOMOC ON)

find_package(QT NAMES Qt5 Qt6 REQUIRED COMPONENTS Core)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Gui Widgets)

if(NOT TARGET Qwt::Qwt)
    find_package(Qwt REQUIRED)
endif()

add_executable(refreshtest WIN32 main.cpp
    CircularBuffer.cpp CircularBuffer.h
    MainWindow.cpp MainWindow.h
    Panel.cpp Panel.cpp
    Plot.cpp Plot.cpp
    Settings.h
)
target_link_libraries(refreshtest PRIVATE Qt5::Gui Qwt::Qwt)
