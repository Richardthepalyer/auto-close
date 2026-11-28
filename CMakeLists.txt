cmake_minimum_required(VERSION 3.15)
cmake_policy(SET CMP0091 NEW)            # lets us pick the static MSVC runtime
project(HotkeyCloser LANGUAGES CXX)
enable_language(RC)                      # icon + manifest + version info live in app.rc

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# MSVC: link the C++ runtime statically -> one .exe, no VC++ redistributable needed
if(MSVC)
  set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

add_executable(HotkeyCloser WIN32 main.cpp app.rc)
# Rebuild the resources when the icon / manifest change
set_source_files_properties(app.rc PROPERTIES OBJECT_DEPENDS
  "${CMAKE_CURRENT_SOURCE_DIR}/icon.ico;${CMAKE_CURRENT_SOURCE_DIR}/app.manifest;${CMAKE_CURRENT_SOURCE_DIR}/resource.h")

target_compile_definitions(HotkeyCloser PRIVATE UNICODE _UNICODE)
target_link_libraries(HotkeyCloser PRIVATE
  user32 gdi32 comctl32 shell32 advapi32 dwmapi uxtheme version)

if(MSVC)
  # The manifest is embedded by app.rc, so stop the linker from generating a second one
  target_compile_options(HotkeyCloser PRIVATE /W3 /utf-8)
  target_link_options(HotkeyCloser PRIVATE /MANIFEST:NO)
else()
  target_link_options(HotkeyCloser PRIVATE -municode -mwindows -static -static-libgcc -static-libstdc++)
endif()
