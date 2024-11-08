cmake_minimum_required(VERSION 3.16)

set(CMAKE_AUTOMOC ON)

find_package(QT NAMES Qt5 Qt6 REQUIRED COMPONENTS Core)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Gui Widgets)

if(NOT TARGET Qwt::Qwt)
    find_package(Qwt REQUIRED)
endif()

add_executable(stockchart WIN32 main.cpp
    GridItem.cpp GridItem.h
    Legend.cpp Legend.h
    Plot.cpp Plot.h
    QuoteFactory.cpp QuoteFactory.h
)
target_link_libraries(stockchart PRIVATE Qt5::Gui Qwt::Qwt)
