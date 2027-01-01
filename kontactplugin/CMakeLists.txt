# SPDX-License-Identifier: CC0-1.0
# SPDX-FileCopyrightText: none
include_directories(${akregator_SOURCE_DIR}/src)

########### next target ###############
add_library(kontact_akregatorplugin MODULE)

qt_add_dbus_interfaces(kontact_akregator_PART_SRCS ${akregator_SOURCE_DIR}/src/org.kde.akregator.part.xml)
target_sources(
    kontact_akregatorplugin
    PRIVATE
        akregator_plugin.cpp
        akregator_plugin.h
        ${kontact_akregator_PART_SRCS}
)

target_link_libraries(
    kontact_akregatorplugin
    KF6::I18n
    KPim6::KontactInterface
    Qt::DBus
)
if(ECM_ENABLE_SANITIZERS MATCHES "undefined")
    # Akregator::Part lives in a MODULE we can't link to, so its typeinfo is unavailable
    target_compile_options(kontact_akregatorplugin PRIVATE -fno-sanitize=vptr)
endif()
if(COMPILE_WITH_UNITY_CMAKE_SUPPORT)
    set_target_properties(
        kontact_akregatorplugin
        PROPERTIES
            UNITY_BUILD
                ON
    )
endif()

########### install files ###############

install(TARGETS kontact_akregatorplugin DESTINATION ${KDE_INSTALL_PLUGINDIR}/pim6/kontact)
