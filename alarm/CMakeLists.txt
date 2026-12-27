# ---------------------------------------------------------------------------
# alarm/ — the alarm engine (merged.md §6). A frontend: it links core and
# installs a platform Notifier. It can ship as its own binary later, which is
# why it is separate from the CLI.
# ---------------------------------------------------------------------------
option(KLEND_BUILD_ALARM "Build the alarm engine frontend" ON)
if(NOT KLEND_BUILD_ALARM)
    return()
endif()

# The daemon and the real notification backend are per platform: a platform repository compiles them and
# defines klend_ario::alarm::makeNotifier().
add_library(klend_ario_alarm STATIC
    src/engine.cc
    src/notifier.cc)
target_include_directories(klend_ario_alarm PUBLIC src)
target_link_libraries(klend_ario_alarm PUBLIC klend_ario_core)
if(MSVC)
    target_compile_options(klend_ario_alarm PRIVATE /W3 /utf-8)
else()
    target_compile_options(klend_ario_alarm PRIVATE -Wall)
endif()
