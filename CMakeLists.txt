cmake_minimum_required(VERSION 3.16)

project(Qwt VERSION 6.3)

option(QwtDesigner "Build Qt Designer plugin for Qwt" Off)
option(QwtExamples "Build Qwt examples" Off)
option(QwtPlayground "Build Qwt playground" Off)
option(QwtTests "Build Qwt tests" Off)
option(QwtSvg "Use Qt SVG" On)
option(QwtPlot "Build QwtPlot" On)
option(QwtOpenGL "Use OpenGL canvas" On)
option(QwtPolar "Build QwtPolar" On)
option(QwtWidgets "Build QwtWidgets" On)
option(QwtDll "Build using shared libraries" ${BUILD_SHARED_LIBS})
option(QwtInstall "Install Qwt library" Off)

include(GNUInstallDirs)
set(QWT_INCLUDE_INSTALL_DIR ${CMAKE_INSTALL_INCLUDEDIR}/qwt)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")
set(CMAKE_PDB_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")
set(CMAKE_COMPILE_PDB_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")

add_subdirectory(src)
add_subdirectory(classincludes)
# add_subdirectory(classincludes)
# add_subdirectory(doc)
if(QwtDesigner)
    add_subdirectory(designer)
endif()
if(QwtExamples)
    add_subdirectory(examples)
endif()
if(QwtPlayground)
    add_subdirectory(playground)
endif()
if(QwtTests)
    enable_testing()
    add_subdirectory(tests)
endif()

if(QwtInstall)
    include(CMakePackageConfigHelpers)
    configure_package_config_file(QwtConfig.cmake.in
        ${CMAKE_CURRENT_BINARY_DIR}/QwtConfig.cmake
        INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/Qwt
    )
    write_basic_package_version_file(
      ${CMAKE_CURRENT_BINARY_DIR}/QwtConfigVersion.cmake
      COMPATIBILITY SameMajorVersion )
    install(FILES ${CMAKE_CURRENT_BINARY_DIR}/QwtConfig.cmake
                  ${CMAKE_CURRENT_BINARY_DIR}/QwtConfigVersion.cmake
            DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/Qwt )
endif()
