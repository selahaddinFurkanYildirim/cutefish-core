project(cutefish-session)
set(TARGET cutefish-session)

pkg_check_modules(Systemd REQUIRED IMPORTED_TARGET libsystemd)

set(SOURCES
    application.cpp
    autostartentries.cpp
    journalstream.cpp
    main.cpp
    processmanager.cpp
    restartpolicy.cpp
    compositorprocess.cpp
    xwaylandenvironment.cpp
    shellprocess.cpp
    shellconnection.cpp
    power.cpp
    userdirectories.cpp
)

add_executable(${TARGET} ${SOURCES})
target_link_libraries(${TARGET}
        cutefish-core-common
        Cutefish::ToolkitBase
        PkgConfig::Systemd
)

install(TARGETS ${TARGET} DESTINATION ${CMAKE_INSTALL_BINDIR})
install(PROGRAMS cutefish-wayland-session DESTINATION ${CMAKE_INSTALL_BINDIR})
# Bound how long logout waits on each portal if its SIGTERM handler wedges.
set(_cutefish_portal_units
    xdg-desktop-portal.service
    xdg-desktop-portal-cutefish.service
    xdg-desktop-portal-gtk.service
    xdg-document-portal.service)
foreach(_portal_unit IN LISTS _cutefish_portal_units)
    install(FILES portal-stop.conf
            DESTINATION /usr/lib/systemd/user/${_portal_unit}.d
            RENAME cutefish-session.conf)
endforeach()
install(FILES cutefish-mimeapps.list DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/applications)
