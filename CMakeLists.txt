cmake_minimum_required(VERSION 3.18)

IF(WIN32)
	# This must be Set before "PROJECT()" is called.
	SET(VCPKG_TARGET_TRIPLET "x64-windows-static")
ENDIF()

PROJECT( MegaGlest LANGUAGES CXX C)

# add additional CMake modules
MESSAGE(STATUS "=====================================================================")
MESSAGE(STATUS "CMAKE_SOURCE_DIR = ${CMAKE_SOURCE_DIR}")
list(APPEND CMAKE_MODULE_PATH ${CMAKE_SOURCE_DIR}/mk/cmake/Modules)

INCLUDE(CheckCXXCompilerFlag)
INCLUDE(CheckCXXSourceRuns)
INCLUDE(CheckCCompilerFlag)

set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_STANDARD_REQUIRED OFF)
set(CMAKE_CXX_EXTENSIONS OFF)

OPTION(BUILD_MEGAGLEST_MODEL_IMPORT_EXPORT_TOOLS "Build model import/export tools" ON)
OPTION(BUILD_MEGAGLEST_MODEL_VIEWER "Build model viewer" ON)
OPTION(BUILD_MEGAGLEST_MAP_EDITOR "Build map editor" ON)
OPTION(BUILD_MEGAGLEST "Build MegaGlest" ON)
OPTION(BUILD_MEGAGLEST_TESTS "Build MegaGlest Unit Tests" OFF)
OPTION(INCLUDE_DATA "Include Game Data in build. If true but no data present, data will be skipped." ON)
OPTION(WANT_SINGLE_INSTALL_DIRECTORY "Use single install directory for everything. It is useful for example for MacOS cpack bundles." OFF)
OPTION(WANT_APPIMAGE "Enable AppImage compatibility" ON)
OPTION(WANT_STATIC_LIBS "Builds as many static libs as possible." OFF)
OPTION(WANT_USE_OpenSSL "Use libOpenSSL during CURL linking." ON)
OPTION(WANT_USE_FriBiDi "Enable libFriBIDi support." ON)
OPTION(WANT_USE_GoogleBreakpad "Enable GoogleBreakpad support." ON)
OPTION(WANT_USE_STREFLOP "Use the library streflop." ON)
OPTION(WANT_USE_XercesC "Enable libXercesC support." OFF)
#SET(CMAKE_VERBOSE_MAKEFILE ON)

#
# *NOTE: This script has been tested and works with GCC, Clang and MSbuild (VS).
# MSBuild requires using vcpkg and installing required libs.
# Script works with Windows, Linux and Mac.
#

# build type
# This doesn't make sense for windows vcxprojs. All types of build produce the same proj.
IF(NOT MSVC)
	IF(NOT CMAKE_BUILD_TYPE)
		SET(CMAKE_BUILD_TYPE "RelWithDebInfo" CACHE STRING "Choose build type: None(CMAKE_CXX_FLAGS or CMAKE_C_FLAGS used) Debug Release RelWithDebInfo MinSizeRel." FORCE)
	ENDIF()

	SET_PROPERTY(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS None Debug Release RelWithDebInfo MinSizeRel)
ENDIF()
IF(UNIX AND NOT "${CMAKE_SYSTEM_NAME}" STREQUAL "Linux")
	OPTION(WANT_DEPRECATION_WARNINGS "Want to see warnings related with deprecated code parts." OFF)
	# We don't wanna see bug reports with deprecation warnings from OSes where game isn't
	# actively developed, and where usually those warnings can make "make log" completely unreadable.
	# Main targets are: bsd and macos

	MARK_AS_ADVANCED(CLEAR wxWidgets_CONFIG_EXECUTABLE)
	# This variable may be sometimes necessary to set manually.
ELSE()
	OPTION(WANT_DEPRECATION_WARNINGS "Want to see warnings related with deprecated code parts." ON)
ENDIF()
IF(NOT WANT_DEPRECATION_WARNINGS)
	ADD_COMPILE_OPTIONS(-Wno-deprecated)
	ADD_COMPILE_OPTIONS(-Wno-deprecated-declarations)
ENDIF()
MARK_AS_ADVANCED(WANT_DEPRECATION_WARNINGS)


IF(NOT CMAKE_VERSION VERSION_LESS "3.1")
    cmake_policy(SET CMP0054 NEW)
ENDIF()

IF(CMAKE_BUILD_TYPE)
	IF(CMAKE_CROSSCOMPILING)
		MESSAGE(STATUS "Build type: ${CMAKE_BUILD_TYPE} Cross")
	ELSE()
		MESSAGE(STATUS "Build type: ${CMAKE_BUILD_TYPE}")
	ENDIF()
ENDIF()

MESSAGE(STATUS "${CMAKE_HOST_SYSTEM_NAME} ${CMAKE_HOST_SYSTEM_PROCESSOR} ${CMAKE_CXX_COMPILER_ID}/${CMAKE_CXX_COMPILER_FRONTEND_VARIANT} ${CMAKE_CXX_COMPILER_VERSION} => ${CMAKE_SYSTEM_NAME} ${CMAKE_SYSTEM_PROCESSOR} ${CMAKE_CXX_COMPILER_ID}/${CMAKE_CXX_COMPILER_FRONTEND_VARIANT} ${CMAKE_CXX_COMPILER_VERSION}")

if(DEFINED ENV{CFLAGS})
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} $ENV{CFLAGS}")
endif()

if(DEFINED ENV{CXXFLAGS})
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} $ENV{CXXFLAGS}")
endif()

IF(NOT WANT_APPIMAGE)
	MESSAGE(STATUS "**Disable appimage code.")
	ADD_COMPILE_DEFINITIONS(NO_APPIMAGE)
ELSEIF((NOT INCLUDE_DATA OR NOT EXISTS "${PROJECT_SOURCE_DIR}/data/glest_game/CMakeLists.txt") AND "${CMAKE_SYSTEM_NAME}" STREQUAL "Linux")
	MESSAGE(STATUS "**AppImage compatiblity + nodata wanted. Adding flag \"APPIMAGE_NODATA\".")
	ADD_COMPILE_DEFINITIONS(APPIMAGE_NODATA)
ENDIF()

IF(CMAKE_CXX_COMPILER_FRONTEND_VARIANT MATCHES "GNU|AppleClang")
	SET(CMAKE_COMPILER_IS_GNUCXX "YES")
	ADD_COMPILE_DEFINITIONS(UNICODE)
	SET(PIC_FLAG "${PIC_FLAG} -fPIC")
	IF(WANT_STATIC_LIBS AND "${CMAKE_SIZEOF_VOID_P}" EQUAL "8")
		# CMAKE_SIZEOF_VOID_P=8 => 64bit
		ADD_COMPILE_OPTIONS("${PIC_FLAG}")
	ENDIF()
	IF(NOT CMAKE_CROSSCOMPILING)
		ADD_COMPILE_OPTIONS(-march=native)
		IF(CMAKE_SYSTEM_PROCESSOR MATCHES "x64|x86_64|AMD64|amd64")
			CHECK_CXX_COMPILER_FLAG("-mfpmath=sse" COMPILER_SUPPORTS_FPMATH_SSE)
			IF(COMPILER_SUPPORTS_FPMATH_SSE)
				ADD_COMPILE_OPTIONS(-mfpmath=sse)
			ENDIF()
		ELSEIF(CMAKE_SYSTEM_PROCESSOR MATCHES "ppc|powerpc")
			CHECK_CXX_COMPILER_FLAG("-mfpmath=altivec" COMPILER_SUPPORTS_FPMATH_ALTIVEC)
			IF(COMPILER_SUPPORTS_FPMATH_ALTIVEC)
				ADD_COMPILE_OPTIONS(-mfpmath=altivec)
			ENDIF()
		ENDIF()
	ENDIF()
	IF(CMAKE_CXX_COMPILER_ID MATCHES "(Apple)?Clang")
		## Compiler flags, CPACK configuration and other Apple specific code.
		IF(APPLE)
			include(${PROJECT_SOURCE_DIR}/mk/macos/CMakeLists.txt)
		ENDIF(APPLE)
		ADD_COMPILE_OPTIONS(-Wno-gnu-alignof-expression)
		ADD_COMPILE_OPTIONS(-fopenmp)
		ADD_COMPILE_OPTIONS(-Wno-switch)
	ELSE()
		ADD_COMPILE_OPTIONS(-fexpensive-optimizations)
		ADD_COMPILE_OPTIONS(-fopenmp-simd)
	ENDIF()
	ADD_COMPILE_OPTIONS(-ftree-vectorize)
	ADD_COMPILE_OPTIONS(-ffunction-sections)
	ADD_COMPILE_OPTIONS(-fdata-sections)
	ADD_COMPILE_OPTIONS(-Wuninitialized)
	ADD_COMPILE_OPTIONS(-Wsign-compare)
	ADD_COMPILE_OPTIONS(-Wunused-function)
	ADD_COMPILE_OPTIONS(-Wunused-variable)
	ADD_COMPILE_OPTIONS(-Wreturn-type)
	ADD_COMPILE_OPTIONS(-fno-strict-aliasing)
	ADD_LINK_OPTIONS(-Wl,--gc-sections)
	IF(CMAKE_BUILD_TYPE MATCHES "MinSizeRel")
		ADD_COMPILE_OPTIONS(-Os)
		ADD_LINK_OPTIONS(-Wl,-s)
	ELSEIF(CMAKE_BUILD_TYPE MATCHES "Debug")
		ADD_COMPILE_OPTIONS(-g3)
	ELSEIF(CMAKE_BUILD_TYPE MATCHES "Release")
		ADD_COMPILE_OPTIONS(-O3)
		ADD_LINK_OPTIONS(-Wl,-s)
	ELSEIF(CMAKE_BUILD_TYPE MATCHES "RelWithDebInfo")
		ADD_COMPILE_OPTIONS(-g)
		ADD_COMPILE_OPTIONS(-O3)
	ELSE()
		MESSAGE(EXIT "Unknown build type!")
	ENDIF()
	# Win32 specific Compiler Flags
	IF(WIN32)
		ADD_COMPILE_DEFINITIONS(_WINDOWS)
		ADD_COMPILE_DEFINITIONS(_WIN32)
		ADD_COMPILE_DEFINITIONS(_STDCALL_SUPPORTED)
		ADD_COMPILE_DEFINITIONS(_M_IX86)
		ADD_COMPILE_DEFINITIONS(XML_LIBRARY)
		ADD_COMPILE_DEFINITIONS(_LIB)
		ADD_COMPILE_DEFINITIONS(CURL_STATICLIB)
	ENDIF()
ELSEIF(CMAKE_CXX_COMPILER_FRONTEND_VARIANT MATCHES "MSVC")
	# Sets the flags MT/ MTd correctly.
	SET(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")

	INCLUDE(ProcessorCount)
	ProcessorCount(N)
	IF(N GREATER 0)
		MESSAGE(STATUS "Will build on ${N} core(s).")
	ELSE()
		SET(N 1)
		MESSAGE(STATUS "Could not find number of cores. Will attempt to build on ${N} core(s).")
	ENDIF()

	# "MP" is build with all cores.
	SET(CMAKE_CXX_FLAGS_RELEASE "${CMAKE_CXX_FLAGS_RELEASE} /MP${N} /utf-8 /permissive-")
	SET(CMAKE_CXX_FLAGS_DEBUG "${CMAKE_CXX_FLAGS_DEBUG} /MP${N} /utf-8 /permissive-")
	SET(CMAKE_CXX_FLAGS_MINSIZEREL "${CMAKE_CXX_FLAGS_MINSIZEREL} /MP${N} /utf-8 /permissive-" )
	SET(CMAKE_CXX_FLAGS_RELWITHDEBINFO "${CMAKE_CXX_FLAGS_RELWITHDEBINFO} /MP${N} /utf-8 /permissive-" )

	SET(MEGAGLEST_DATA_INSTALL_PATH "${CMAKE_INSTALL_PREFIX}/" CACHE STRING "The installation path for data files ${COMMON_INFO_ABOUT_PATH}")
	SET(MEGAGLEST_INI_INSTALL_PATH "${MEGAGLEST_DATA_INSTALL_PATH}" CACHE STRING "Install path for ini files")
ELSE()
	MESSAGE(EXIT "No supported compiler frontend detected!")
ENDIF()
MESSAGE(STATUS "=====================================================================")

if(NOT CMAKE_C_COMPILER_LAUNCHER)
    find_program(CCACHE_PROGRAM ccache)
    if(CCACHE_PROGRAM)
        set(CMAKE_C_COMPILER_LAUNCHER ${CCACHE_PROGRAM} CACHE STRING "C Compiler Launcher" FORCE)
        set(CMAKE_CXX_COMPILER_LAUNCHER ${CCACHE_PROGRAM} CACHE STRING "CXX Compiler Launcher" FORCE)
        message("ccache found and it will be used for compiling")
    else()
        message("ccache not found")
    endif()
endif()

INCLUDE(FindPkgConfig)
FIND_PROGRAM(HELP2MAN "help2man")

set(XVFB_EXEC "")
find_program(XVFB_RUN NAMES "xvfb-run")
if (NOT ${XVFB_RUN} MATCHES "XVFB_RUN-NOTFOUND")
	set(XVFB_EXEC ${XVFB_RUN})
	message(STATUS "Using xvfb-run to run man2help.")
endif()
MARK_AS_ADVANCED(HELP2MAN XVFB_RUN)

include(${CMAKE_SOURCE_DIR}/mk/cmake/Modules/SpecialMacros.cmake)
include(${CMAKE_SOURCE_DIR}/mk/cmake/Modules/ReqVersAndStaticConf.cmake)

SET(PKG_NAME "megaglest")
# read version
FILE(READ ${PROJECT_SOURCE_DIR}/source/glest_game/facilities/game_util.cpp MG_VERSION_H_CONTENTS)
MESSAGE(STATUS "Determining version number system type to use:")
SET(Begin_otv_string "string glestVersionString")
STRING(REGEX MATCH "${Begin_otv_string}[ \t]*=[ \t]*\"[ \t]*v[ \t]*([0-9][^\\.]*)(\\.)([^\\.]*)(\\.)([^\"\\.;]*)\";" _threePartMatch "${MG_VERSION_H_CONTENTS}")
STRING(REGEX MATCH "${Begin_otv_string}[ \t]*=[ \t]*\"[ \t]*v[ \t]*([0-9][^\\.]*)(\\.)([^\"\\.;]*)\";" _twoPartMatch "${MG_VERSION_H_CONTENTS}")
STRING(REGEX MATCH "${Begin_otv_string}[ \t]*=[ \t]*\"[ \t]*v[ \t]*([0-9][^\"\\.;]*)\";" _onePartMatch "${MG_VERSION_H_CONTENTS}")
IF(_threePartMatch)
	MESSAGE(STATUS "** Trying 3 part versioning ")
	STRING(REGEX REPLACE "[^=]*=[ \t]*\"[ \t]*v[ \t]*([0-9][^\\.]*)\\.[^\\.]*\\..*" "\\1" VER_MAJOR "${_threePartMatch}")
	STRING(REGEX REPLACE "[^=]*=[ \t]*\"[ \t]*v[ \t]*[0-9][^\\.]*\\.([^\\.]*)\\..*" "\\1" VER_MINOR "${_threePartMatch}")
	STRING(REGEX REPLACE "[^=]*=[ \t]*\"[ \t]*v[ \t]*[0-9][^\\.]*\\.[^\\.]*\\.([^\"\\.;]*).*" "\\1" VER_PATCH "${_threePartMatch}")
	SET(MEGAGLEST_VERSION "${VER_MAJOR}.${VER_MINOR}.${VER_PATCH}")
ELSEIF(_twoPartMatch)
	MESSAGE(STATUS "** Trying 2 part versioning ")
	STRING(REGEX REPLACE "[^=]*=[ \t]*\"[ \t]*v[ \t]*([0-9][^\\.]*)\\..*" "\\1" VER_MAJOR "${_twoPartMatch}")
	STRING(REGEX REPLACE "[^=]*=[ \t]*\"[ \t]*v[ \t]*[0-9][^\\.]*\\.([^\"\\.;]*).*" "\\1" VER_MINOR "${_twoPartMatch}")
	SET(VER_PATCH "0")
	SET(MEGAGLEST_VERSION "${VER_MAJOR}.${VER_MINOR}")
ELSEIF(_onePartMatch)
	MESSAGE(STATUS "** Trying 1 part versioning ")
	STRING(REGEX REPLACE "[^=]*=[ \t]*\"[ \t]*v[ \t]*([0-9][^\"\\.;]*).*" "\\1" VER_MAJOR "${_onePartMatch}")
	SET(VER_MINOR "0")
	SET(VER_PATCH "0")
	SET(MEGAGLEST_VERSION "${VER_MAJOR}")
ENDIF()
FOREACH(ver_var VER_MAJOR;VER_MINOR;VER_PATCH;MEGAGLEST_VERSION)
	STRING(REGEX REPLACE "[ \t]" "" "${ver_var}" "${${ver_var}}")
ENDFOREACH()
MESSAGE(STATUS "Detected MegaGlest Version is [v${MEGAGLEST_VERSION}] ")

# Define your extra flags in a list
set(EXTRA_FLAGS
	# https://github.com/MegaGlest/megaglest-source/issues/275
    "-Werror=odr"
    "-Werror=lto-type-mismatch"
    "-Werror=strict-aliasing"
    "-Wall"
    # Note: These two may not be needed globally. They are added in the original
    # Streflop Makefile and may only be recommended for building streflop itself,
    # not applications that link to streflop.
    "-frounding-math"
    "-fsignaling-nans"
)

if(CMAKE_BUILD_TYPE STREQUAL "Release")
    include(CheckIPOSupported)
    check_ipo_supported(RESULT result OUTPUT output)

    if(result)
        message(STATUS "IPO (LTO) is supported: enabling for Release build.")
        set(CMAKE_INTERPROCEDURAL_OPTIMIZATION TRUE)
    else()
        message(STATUS "IPO (LTO) is not supported: ${output}")
    endif()
else()
    # Add other flags that will be added if NOT RELEASE)
    #list(APPEND EXTRA_FLAGS ...)
    add_compile_definitions(_GLIBCXX_ASSERTIONS)
endif()

# Loop through each flag and check for both C++ and C compilers
foreach(flag ${EXTRA_FLAGS})
    # Check for C++ compiler
    check_cxx_compiler_flag(${flag} CXX_SUPPORTS_${flag})
    if(CXX_SUPPORTS_${flag})
        message(STATUS "C++ compiler supports flag ${flag}")
        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${flag}")
    else()
        message(STATUS "C++ compiler does not support flag ${flag}")
    endif()

    # Check for C compiler
    check_c_compiler_flag(${flag} C_SUPPORTS_${flag})
    if(C_SUPPORTS_${flag})
        message(STATUS "C compiler supports flag ${flag}")
        set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${flag}")
    else()
        message(STATUS "C compiler does not support flag ${flag}")
    endif()
endforeach()

	#SET(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall")
    #MESSAGE(STATUS "*TEST: Checking for max SSE LEVEL [${FORCE_MAX_SSE_LEVEL}]")

	OPTION(FORCE_STREFLOP_SOFTWRAPPER "Set the streflop library to be forced to use the software emulator" OFF)
    IF(NOT FORCE_MAX_SSE_LEVEL AND NOT FORCE_STREFLOP_SOFTWRAPPER)
        SET(FORCE_MAX_SSE_LEVEL "1" CACHE STRING "Set the max SSE level to use if supported (0-3)")
    ENDIF()

    IF(NOT FORCE_STREFLOP_SOFTWRAPPER)
        MESSAGE(STATUS "*NOTE: Checking for max SSE LEVEL [${FORCE_MAX_SSE_LEVEL}]")
        special_check_for_sse( ${FORCE_MAX_SSE_LEVEL} )
    ENDIF()

    IF(WANT_USE_STREFLOP)
	    ADD_COMPILE_DEFINITIONS(USE_STREFLOP)
	    ADD_COMPILE_DEFINITIONS(STREFLOP_RANDOM_GEN_SIZE=32)
	    ADD_COMPILE_DEFINITIONS(LIBM_COMPILING_FLT32)
	    ADD_COMPILE_DEFINITIONS(N_SPECIALIZED=32)

	    IF(HAS_SSE_EXTENSIONS AND NOT ${FORCE_MAX_SSE_LEVEL} MATCHES "0" AND NOT FORCE_STREFLOP_SOFTWRAPPER)
		    ADD_COMPILE_DEFINITIONS(STREFLOP_SSE)
		    MESSAGE(STATUS "*NOTE: using SSE for STREFLOP.")
	    ELSE()
		    IF(NOT FORCE_STREFLOP_SOFTWRAPPER)
			    special_check_for_x87()
		    ENDIF()

		    IF(HAS_X87_SUPPORT AND NOT FORCE_STREFLOP_SOFTWRAPPER)
			    ADD_COMPILE_DEFINITIONS(STREFLOP_X87)
			    MESSAGE(STATUS "*NOTE: using X87 for STREFLOP.")
		    ELSE()
			    ADD_COMPILE_DEFINITIONS(STREFLOP_SOFT)
			    MESSAGE(STATUS "*NOTE: using SOFT emulation for STREFLOP.")
		    ENDIF()
	    ENDIF()
    ELSE()
	    MESSAGE(STATUS "*WARNING: Disabled use of STREFLOP! Out of synchs may occur")
    ENDIF()

	check_cxx_source_runs("
	#include <execinfo.h>
	#include <stdio.h>
	int main()
	{
const size_t max_depth = 6;
void *stack_addrs[max_depth];
size_t stack_depth = backtrace(stack_addrs, max_depth);
	}"
	HAS_GCC_BACKTRACE)

	IF(HAS_GCC_BACKTRACE)
		message(STATUS "Found GCC backtrace lib, will support backtraces")
		ADD_COMPILE_DEFINITIONS(HAS_GCC_BACKTRACE)
	ELSE()
		message(STATUS "**WARNING DID NOT Find GCC backtrace lib")
	ENDIF()


    # see if this fixes compile issue for tomreyn: libpthread.so.0: error adding symbols: DSO missing from command line
    IF(UNIX)
        MESSAGE(STATUS "*NOTE: Apply fix for: libpthread.so.0: error adding symbols: DSO missing from command line")
        set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -pthread")
        set(CMAKE_EXE_LINKER_FLAGS_DEBUG "${CMAKE_EXE_LINKER_FLAGS_DEBUG} -pthread")
        SET(CMAKE_EXE_LINKER_FLAGS_RELEASE "${CMAKE_EXE_LINKER_FLAGS_RELEASE} -pthread")
        SET(CMAKE_EXE_LINKER_FLAGS_MINSIZEREL "${CMAKE_EXE_LINKER_FLAGS_MINSIZEREL} -pthread")
    ENDIF()

	SET(COMMON_INFO_ABOUT_PATH "(if the path is relative then is appended to the CMAKE_INSTALL_PREFIX)")
	IF(CMAKE_INSTALL_PREFIX STREQUAL "")
		MESSAGE(STATUS "*NOTE: NOT USING a Custom Data Install Path...")
	ELSE()
		IF(WANT_SINGLE_INSTALL_DIRECTORY AND NOT MEGAGLEST_SINGLE_DIRECTORY_INSTALL_PATH)
			SET(MEGAGLEST_SINGLE_DIRECTORY_INSTALL_PATH "megaglest-game/" CACHE STRING "The single directory installation path for game ${COMMON_INFO_ABOUT_PATH}")
		ENDIF()
		IF(NOT MEGAGLEST_BIN_INSTALL_PATH AND NOT WANT_SINGLE_INSTALL_DIRECTORY)
			SET(MEGAGLEST_BIN_INSTALL_PATH "bin/" CACHE STRING "The installation path for binaries ${COMMON_INFO_ABOUT_PATH}")
		ENDIF()
		IF(NOT MEGAGLEST_DATA_INSTALL_PATH AND NOT WANT_SINGLE_INSTALL_DIRECTORY)
			SET(MEGAGLEST_DATA_INSTALL_PATH "share/megaglest/" CACHE STRING "The installation path for data files ${COMMON_INFO_ABOUT_PATH}")
		ENDIF()
		SET(MEGAGLEST_INI_INSTALL_PATH "${MEGAGLEST_DATA_INSTALL_PATH}")
		IF(NOT MEGAGLEST_DESKTOP_INSTALL_PATH AND NOT WANT_SINGLE_INSTALL_DIRECTORY)
			SET(MEGAGLEST_DESKTOP_INSTALL_PATH "share/applications/" CACHE STRING "The installation path for desktop files ${COMMON_INFO_ABOUT_PATH}")
		ENDIF()
		IF(NOT MEGAGLEST_ICON_INSTALL_PATH AND NOT WANT_SINGLE_INSTALL_DIRECTORY)
			SET(MEGAGLEST_ICON_INSTALL_PATH "share/pixmaps/" CACHE STRING "The installation path for icon files ${COMMON_INFO_ABOUT_PATH}")
		ENDIF()
		IF(NOT MEGAGLEST_MANPAGE_INSTALL_PATH AND NOT WANT_SINGLE_INSTALL_DIRECTORY)
			SET(MEGAGLEST_MANPAGE_INSTALL_PATH "share/man/man6/" CACHE STRING "The installation path for manpage files ${COMMON_INFO_ABOUT_PATH}")
		ENDIF()
		IF(WANT_SINGLE_INSTALL_DIRECTORY)
			FOREACH(MG_PATH BIN DATA INI DESKTOP ICON)
				IF(NOT MEGAGLEST_${MG_PATH}_INSTALL_PATH)
					SET(MEGAGLEST_${MG_PATH}_INSTALL_PATH "${MEGAGLEST_SINGLE_DIRECTORY_INSTALL_PATH}")
				ENDIF()
			ENDFOREACH()
		ENDIF()
		IF(NOT WANT_SINGLE_INSTALL_DIRECTORY)
			FOREACH(MG_PATH DATA INI)
				IF(IS_ABSOLUTE "${MEGAGLEST_${MG_PATH}_INSTALL_PATH}")
					SET(MEGAGLEST_FULL_${MG_PATH}_INSTALL_PATH "${MEGAGLEST_${MG_PATH}_INSTALL_PATH}/")
				ELSE()
					SET(MEGAGLEST_FULL_${MG_PATH}_INSTALL_PATH "${CMAKE_INSTALL_PREFIX}/${MEGAGLEST_${MG_PATH}_INSTALL_PATH}/")
				ENDIF()
				STRING(REGEX REPLACE "//+" "/" MEGAGLEST_FULL_${MG_PATH}_INSTALL_PATH "${MEGAGLEST_FULL_${MG_PATH}_INSTALL_PATH}")
			ENDFOREACH()

			IF(NOT CUSTOM_DATA_INSTALL_PATH)
				SET(CUSTOM_DATA_INSTALL_PATH "${MEGAGLEST_FULL_DATA_INSTALL_PATH}")
				# ^ someday this intermediate step may be removed
			ENDIF()
			SET(CUSTOM_INSTALL_PATHS_VALUES "-DCUSTOM_DATA_INSTALL_PATH=${CUSTOM_DATA_INSTALL_PATH}")
		ENDIF()

		#SET(PKG_DATADIR ${CUSTOM_DATA_INSTALL_PATH_VALUE})
		#SET(PKG_BINDIR ${MEGAGLEST_BIN_INSTALL_PATH})
		# ^ hard to tell for what it is needed and most likely both were set to wrong values, so let's try to not use them
		MESSAGE(STATUS "*NOTE: Custom Data Install Path is [${CUSTOM_DATA_INSTALL_PATH}]")
	ENDIF()

	string(TOUPPER "${CMAKE_BUILD_TYPE}" MG_BUILD_TYPE)
	SET(CMAKE_CXX_FLAGS_${MG_BUILD_TYPE} "${CMAKE_CXX_FLAGS_${MG_BUILD_TYPE}} ${CUSTOM_INSTALL_PATHS_VALUES}")

	# We do some funky character escaping to get the right stuff written out to
	# the final Makefile so we get the GIT Global Revsion #
	string(REPLACE "'" "\"" CMAKE_CXX_FLAGS_${MG_BUILD_TYPE} "${CMAKE_CXX_FLAGS_${MG_BUILD_TYPE}}")

	message(STATUS "CMAKE_CXX_FLAGS_${MG_BUILD_TYPE}: ${CMAKE_CXX_FLAGS_${MG_BUILD_TYPE}}")



IF(NOT MG_CMAKE_INSTALL_PREFIX AND NOT CMAKE_INSTALL_PREFIX STREQUAL "")
	SET(MG_CMAKE_INSTALL_PREFIX "${CMAKE_INSTALL_PREFIX}")
ENDIF()
MESSAGE(STATUS "**NOTE: MG_CMAKE_INSTALL_PREFIX is [${MG_CMAKE_INSTALL_PREFIX}]")

SET(SDL_WINDOWS_DIR_DINC "SDL-2.0.x")
SET(SDL_VERSION_NAME "SDL2")
SET(SDL_VERSION_SNAME "sdl")

OPTION(WANT_DEV_OUTPATH "Use developer friendly output paths." OFF)
IF(UNIX AND "${CMAKE_SYSTEM_NAME}" STREQUAL "Linux")
	SET(MEGAGLEST_FRIENDLY_OUTPUT_PATH "${PROJECT_SOURCE_DIR}/mk/linux/")
ELSEIF(UNIX AND APPLE)
	SET(MEGAGLEST_FRIENDLY_OUTPUT_PATH "${PROJECT_SOURCE_DIR}/mk/macos/")
ELSEIF(UNIX AND NOT APPLE)
	SET(MEGAGLEST_FRIENDLY_OUTPUT_PATH "${PROJECT_SOURCE_DIR}/mk/other_unix/")
ELSEIF(WIN32)
	SET(MEGAGLEST_FRIENDLY_OUTPUT_PATH "${PROJECT_SOURCE_DIR}/mk/windoze/")
ELSE()
	SET(MEGAGLEST_FRIENDLY_OUTPUT_PATH "${PROJECT_SOURCE_DIR}/data/glest_game/")
ENDIF()

# Set VS project exe outputs.
IF(MSVC)
	SET(CMAKE_RUNTIME_OUTPUT_DIRECTORY_RELEASE ${MEGAGLEST_FRIENDLY_OUTPUT_PATH})
	SET(CMAKE_RUNTIME_OUTPUT_DIRECTORY_DEBUG ${MEGAGLEST_FRIENDLY_OUTPUT_PATH})
	SET(CMAKE_RUNTIME_OUTPUT_DIRECTORY_MINSIZEREL ${MEGAGLEST_FRIENDLY_OUTPUT_PATH})
	SET(CMAKE_RUNTIME_OUTPUT_DIRECTORY_RELWITHDEBINFO ${MEGAGLEST_FRIENDLY_OUTPUT_PATH})
ENDIF()

# Check if sources exist
IF(EXISTS "${PROJECT_SOURCE_DIR}/source/")
	MESSAGE(STATUS "**Found game source code.")

	ADD_SUBDIRECTORY( ${PROJECT_SOURCE_DIR}/source )
	#if(wxWidgets_FOUND)
	  ADD_SUBDIRECTORY( ${PROJECT_SOURCE_DIR}/source/glest_map_editor )
	  ADD_SUBDIRECTORY( ${PROJECT_SOURCE_DIR}/source/g3d_viewer )
	#else()
	#  MESSAGE(STATUS "WARNING... the following game tools will NOT be built since we cannot find wxWidgets on this machine")
	#  MESSAGE(STATUS "map editor, g3d viewer")
	#endif()
	ADD_SUBDIRECTORY( ${PROJECT_SOURCE_DIR}/source/tools/glexemel )
ENDIF()

# Check if data exist
IF(INCLUDE_DATA AND EXISTS "${PROJECT_SOURCE_DIR}/data/glest_game/CMakeLists.txt")
    MESSAGE(STATUS "**Found game data.")
	ADD_SUBDIRECTORY( ${PROJECT_SOURCE_DIR}/data/glest_game )
ENDIF()

#get_directory_property( DirDefs COMPILE_DEFINITIONS )
#MESSAGE(STATUS ">>>> NOTICE Compiler definitions used: ${DirDefs}")
#MESSAGE(STATUS "END of compile defs...")

IF(NOT DEFINED CPACK_GENERATOR)
	SET(CPACK_GENERATOR "DEB")
ENDIF()
# CPack configuration shared accross platforms
SET(CPACK_PACKAGE_NAME ${PKG_NAME})
IF(INCLUDE_DATA AND EXISTS "${PROJECT_SOURCE_DIR}/data/glest_game/others/megaglest-long-description.txt.in")
	FILE(READ "${PROJECT_SOURCE_DIR}/data/glest_game/others/megaglest-long-description.txt.in" MEGAGLEST_LONG_DESCRIPTION)
	SET(CPACK_PACKAGE_DESCRIPTION_SUMMARY "${MEGAGLEST_LONG_DESCRIPTION}")
ELSE()
	SET(CPACK_PACKAGE_DESCRIPTION_SUMMARY "MegaGlest")
ENDIF()
SET(CPACK_PACKAGE_VENDOR "megaglest.org")
#SET(CPACK_PACKAGE_DESCRIPTION_FILE "${CMAKE_CURRENT_SOURCE_DIR}/README")
#SET(CPACK_RESOURCE_FILE_LICENSE "${CMAKE_CURRENT_SOURCE_DIR}/COPYING")
SET(CPACK_PACKAGE_INSTALL_DIRECTORY "megaglest")
SET(CPACK_PACKAGING_INSTALL_PREFIX "${CMAKE_INSTALL_PREFIX}")
SET(CPACK_PACKAGE_VERSION "${MEGAGLEST_VERSION}")
SET(CPACK_PACKAGE_VERSION_MAJOR "${VER_MAJOR}")
SET(CPACK_PACKAGE_VERSION_MINOR "${VER_MINOR}")
SET(CPACK_PACKAGE_VERSION_PATCH "${VER_PATCH}")

IF("${CPACK_GENERATOR}" STREQUAL "DEB")
	SET(CPACK_DEBIAN_PACKAGE_MAINTAINER "Mark Vejvoda") #required
	SET(CPACK_DEBIAN_PACKAGE_SECTION "games")
	SET(CPACK_DEBIAN_PACKAGE_SHLIBDEPS ON)
	SET(CPACK_DEBIAN_PACKAGE_SUGGESTS "p7zip-full")
ENDIF()
IF("${CPACK_GENERATOR}" STREQUAL "NSIS")
	SET(CPACK_NSIS_DISPLAY_NAME "MegaGlest")
	SET(CPACK_NSIS_MUI_ICON "${PROJECT_SOURCE_DIR}/mk/windoze/glest.ico")
	SET(CPACK_PACKAGE_ICON "${PROJECT_SOURCE_DIR}/mk/windoze/megaglest.ico")
	SET(CPACK_NSIS_URL_INFO_ABOUT "https://megaglest.org")
ENDIF()

INCLUDE(CPack)

get_directory_property( DirDefs DIRECTORY ${CMAKE_SOURCE_DIR} COMPILE_DEFINITIONS )
foreach( d ${DirDefs} )
    message( STATUS "=====> Found Define: " ${d} )
endforeach()
#MESSAGE( STATUS "=====> DirDefs: " ${DirDefs} )
#MESSAGE(STATUS "*** Compiler definitions are [${COMPILE_DEFINITIONS}]")

MARK_AS_ADVANCED(${SDL_VERSION_NAME}MAIN_LIBRARY)
MARK_AS_ADVANCED(${SDL_VERSION_NAME}_INCLUDE_DIR)
MARK_AS_ADVANCED(${SDL_VERSION_NAME}_LIBRARY)
MARK_AS_ADVANCED(wxWidgets_CONFIG_EXECUTABLE)
MARK_AS_ADVANCED(wxWidgets_wxrc_EXECUTABLE)
MARK_AS_ADVANCED(wxWidgets_USE_DEBUG)
