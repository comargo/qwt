cmake_minimum_required(VERSION 3.16)

set(CMAKE_AUTOMOC ON)

find_package(QT NAMES Qt5 Qt6 REQUIRED COMPONENTS Core)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Gui Widgets)

if(NOT TARGET Qwt::Qwt)
    find_package(Qwt REQUIRED)
endif()

add_executable(controls WIN32 main.cpp
    DialBox.cpp DialBox.h
    DialTab.cpp DialTab.h
    KnobBox.cpp KnobBox.h
    KnobTab.cpp KnobTab.h
    SliderBox.cpp SliderBox.h
    SliderTab.cpp SliderTab.h
    WheelBox.cpp WheelBox.h
    WheelTab.cpp WheelTab.h
)
target_link_libraries(controls PRIVATE Qt5::Gui Qwt::Qwt)
