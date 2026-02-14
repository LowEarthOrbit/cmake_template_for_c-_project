add_executable(intro main.cpp)

target_link_libraries(
  intro
  PRIVATE cmake_template_for_c__project::cmake_template_for_c__project_options
          cmake_template_for_c__project::cmake_template_for_c__project_warnings)

target_link_system_libraries(
  intro
  PRIVATE
          CLI11::CLI11
          fmt::fmt
          spdlog::spdlog
          lefticus::tools
          ftxui::screen
          ftxui::dom
          ftxui::component)


cmake_template_for_c__project_configure_linker(intro)

target_include_directories(intro PRIVATE "${CMAKE_BINARY_DIR}/configured_files/include")

# Apply WASM-specific configuration
if(EMSCRIPTEN)
  cmake_template_for_c__project_configure_wasm_target(intro
    TITLE "Intro - FTXUI Sample"
    DESCRIPTION "FTXUI-based terminal application"
  )
endif()
