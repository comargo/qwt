cmake_minimum_required(VERSION 3.16)

#find_package(QT NAMES Qt5 Qt6 REQUIRED COMPONENTS Core)
#find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Gui Widgets)

if(NOT TARGET Qwt::Qwt)
    find_package(Qwt REQUIRED)
endif()

add_executable(splineprof main.cpp)
target_link_libraries(splineprof PRIVATE Qwt::Qwt)

add_test(NAME splineprof COMMAND splineprof)
