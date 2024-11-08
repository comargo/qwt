cmake_minimum_required(VERSION 3.16)

set(CMAKE_AUTOMOC ON)

find_package(QT NAMES Qt5 Qt6 REQUIRED COMPONENTS Core)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Gui Widgets)

if(NOT TARGET Qwt::Qwt)
    find_package(Qwt REQUIRED)
endif()

add_executable(realtime WIN32 main.cpp
    IncrementalPlot.cpp IncrementalPlot.h
    MainWindow.cpp MainWindow.h
    RandomPlot.cpp RandomPlot.h
    ScrollBar.cpp ScrollBar.h
    ScrollZoomer.cpp ScrollZoomer.h
)
target_link_libraries(realtime PRIVATE Qt5::Gui Qwt::Qwt)
