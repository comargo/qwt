cmake_minimum_required(VERSION 3.16)

#find_package(QT NAMES Qt5 Qt6 REQUIRED COMPONENTS Core)
#find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Gui Widgets)

if(NOT TARGET Qwt::Qwt)
    find_package(Qwt REQUIRED)
endif()

add_executable(splinetest main.cpp)
target_link_libraries(splinetest PRIVATE Qwt::Qwt)

add_test(NAME splinetest COMMAND splinetest)
