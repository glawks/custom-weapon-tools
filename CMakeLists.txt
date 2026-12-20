# Tools for the OpenRAC custom weapon framework (glawks/openrac-custom-weapons-prototype):
# research and diagnostic mods that are not part of the framework itself.
#
#   python3 tools/fetch_sdk.py          # the SDK sdk.lock pins, into .sdk/
#   cmake -S . -B build -G Ninja
#   cmake --build build
#   python3 .sdk/openrac-mod-sdk-*/tools/package_mod.py build/package/orw_id_probe -o dist
cmake_minimum_required(VERSION 3.20)
project(custom_weapon_tools LANGUAGES C CXX)

if(MSVC)
  add_compile_options(/utf-8)
endif()

if(NOT OpenRACMod_DIR)
  if(DEFINED OPENRAC_SDK)
    set(OpenRACMod_DIR "${OPENRAC_SDK}/cmake")
  else()
    file(READ "${CMAKE_CURRENT_SOURCE_DIR}/sdk.lock" lock)
    string(JSON sdk_version GET "${lock}" version)
    set(OpenRACMod_DIR "${CMAKE_CURRENT_SOURCE_DIR}/.sdk/openrac-mod-sdk-${sdk_version}/cmake")
    if(NOT EXISTS "${OpenRACMod_DIR}/OpenRACModConfig.cmake")
      message(FATAL_ERROR "No OpenRAC mod SDK ${sdk_version}: run python3 tools/fetch_sdk.py first "
                          "(or pass -DOPENRAC_SDK=<an unpacked SDK>)")
    endif()
  endif()
endif()
find_package(OpenRACMod 1.42 REQUIRED)

# The read-only borrowed-id probe (stage 1 of the framework).
add_subdirectory(probes/id-probe)
