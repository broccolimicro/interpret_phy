# This module is included by the Bok root build.
set(sources
    interpret_phy/export.cpp
    interpret_phy/import.cpp
)
add_library(bok_interpret_phy STATIC ${sources})
target_include_directories(bok_interpret_phy PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_interpret_phy PUBLIC bok_phy bok_boolean bok_common)
target_link_libraries(bok_interpret_phy PUBLIC gdstk::gdstk)

if(BUILD_TESTING)
    set(test_sources)
    if(test_sources)
        add_executable(bok_interpret_phy_test ${test_sources})
        target_include_directories(bok_interpret_phy_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_interpret_phy_test PRIVATE bok_interpret_phy bok_phy bok_boolean bok_common GTest::gtest_main)
        add_test(NAME interpret_phy COMMAND bok_interpret_phy_test)
    endif()
endif()
