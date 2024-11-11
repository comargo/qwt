cmake_minimum_required(VERSION 3.16)

set(CMAKE_AUTOMOC On)
set(CMAKE_AUTORCC On)

find_package(QT NAMES Qt5 Qt6 REQUIRED COMPONENTS Core)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Designer)
add_library(qwt_designer_plugin MODULE qwt_designer_plugin.cpp qwt_designer_plugin.qrc)
target_link_libraries(qwt_designer_plugin PRIVATE Qt${QT_VERSION_MAJOR}::Designer Qwt::Qwt)

if(QwtInstall)
    install(TARGETS qwt_designer_plugin
        LIBRARY DESTINATION plugins/designer
    )
endif()
