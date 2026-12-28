# SPDX-License-Identifier: CC0-1.0
# SPDX-FileCopyrightText: none
include_directories(
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_BINARY_DIR}
)
include(ECMMarkNonGuiExecutable)
add_executable(akregatorstorageexporter)
ecm_mark_nongui_executable(akregatorstorageexporter)

target_sources(akregatorstorageexporter PRIVATE akregatorstorageexporter.cpp)
target_link_libraries(
    akregatorstorageexporter
    KF6::Syndication
    akregatorprivate
    KF6::I18n
)

install(
    TARGETS
        akregatorstorageexporter
        ${KDE_INSTALL_TARGETS_DEFAULT_ARGS}
)
