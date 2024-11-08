cmake_minimum_required(VERSION 3.16)

set(CMAKE_AUTOMOC ON)

find_package(QT NAMES Qt5 Qt6 REQUIRED COMPONENTS Core)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Gui Widgets)

if(NOT TARGET Qwt::Qwt)
    find_package(Qwt REQUIRED)
endif()

add_executable(cpuplot WIN32 main.cpp
    CpuPieMarker.cpp CpuPieMarker.h
    CpuPlot.cpp CpuPlot.h
    CpuStat.cpp CpuStat.h
)
target_link_libraries(cpuplot PRIVATE Qt5::Gui Qwt::Qwt)
