cmake_minimum_required(VERSION 3.16)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)

find_package(Qt6 6.5 REQUIRED COMPONENTS Widgets Multimedia)

# Official Qt 6.5 Linux binaries (installer and aqt) link libQt6Core against
# ICU 56. Ubuntu 24.04 and Linux Mint 22 ship ICU 74, so the link fails with
# undefined references such as ucal_get_56 unless the ICU 56 SONAMEs are
# visible to the linker. Qt's runpath is the directory that contains libQt6Core.
function(legionaura_require_qt_icu)
    if(NOT TARGET Qt6::Core)
        return()
    endif()

    set(_qtcore "")
    foreach(_cfg RELEASE RELWITHDEBINFO MINSIZEREL DEBUG "")
        if(_cfg STREQUAL "")
            get_target_property(_loc Qt6::Core IMPORTED_LOCATION)
        else()
            get_target_property(_loc Qt6::Core "IMPORTED_LOCATION_${_cfg}")
        endif()
        if(_loc AND NOT _loc MATCHES "NOTFOUND$" AND EXISTS "${_loc}")
            set(_qtcore "${_loc}")
            break()
        endif()
    endforeach()
    if(NOT _qtcore)
        return()
    endif()

    execute_process(
        COMMAND readelf -d "${_qtcore}"
        OUTPUT_VARIABLE _dyn
        RESULT_VARIABLE _readelf_rc
        ERROR_QUIET
    )
    if(NOT _readelf_rc EQUAL 0 OR NOT _dyn MATCHES "libicuuc\\.so\\.56")
        return()
    endif()

    get_filename_component(_qtlib "${_qtcore}" DIRECTORY)
    execute_process(COMMAND ldconfig -p OUTPUT_VARIABLE _ldconfig ERROR_QUIET)

    set(_missing "")
    foreach(_soname libicuuc.so.56 libicui18n.so.56 libicudata.so.56)
        string(REPLACE "." "\\." _soname_re "${_soname}")
        if(EXISTS "${_qtlib}/${_soname}" OR _ldconfig MATCHES "${_soname_re}([^0-9]|$)")
            continue()
        endif()
        string(APPEND _missing "  ${_soname}\n")
    endforeach()
    if(NOT _missing)
        return()
    endif()

    message(FATAL_ERROR
        "This Qt build (${_qtcore}) is linked against ICU 56, but these libraries were not found:\n"
        "${_missing}"
        "Put them in ${_qtlib} (next to libQt6Core.so).\n"
        "Ubuntu 24.04 and Linux Mint 22 ship ICU 74, which does not provide these SONAMEs.\n"
        "The matching binaries are in Fedora 24's libicu-56.1-4.fc24.x86_64 package\n"
        "(the icu package of that release contains the tools only).")
endfunction()
legionaura_require_qt_icu()

find_package(Threads REQUIRED)
find_package(PkgConfig REQUIRED)
pkg_check_modules(LIBUSB REQUIRED libusb-1.0)

include_directories(
    ${LIBUSB_INCLUDE_DIRS}
    ${CMAKE_SOURCE_DIR}/lib
    ${CMAKE_CURRENT_SOURCE_DIR}
)

add_executable(legionaura-gui
    main.cpp
    MainWindow.cpp
    ScreenSync.cpp
    ScreenSync.h
    ScreenColors.h
    MainWindow.h
    MainWindow.ui
    KeyboardPreview.cpp
    KeyboardPreview.h
    accent/AccentProvider.h
    accent/AccentManager.h
    accent/AccentManager.cpp
)

target_link_libraries(legionaura-gui
    Qt6::Widgets
    Qt6::Multimedia
    Threads::Threads
    ${LIBUSB_LIBRARIES}
    legionaura_lib
)

install(TARGETS legionaura-gui
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
