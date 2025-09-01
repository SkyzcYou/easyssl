#
# Copyright (C) 2020-2025 QuasarApp.
# Distributed under the GPLv3 software license, see the accompanying
# Everyone is permitted to copy and distribute verbatim copies
# of this license document, but changing it is not allowed.
#

cmake_minimum_required(VERSION 3.19)

get_filename_component(CURRENT_PROJECT_DIR ${CMAKE_CURRENT_SOURCE_DIR} NAME)

set(CURRENT_PROJECT "${PROJECT_NAME}")
add_definitions(-DEASYSSL_LIBRARY)

# 设置 OpenSSL 路径 (Windows)
if(WIN32 AND NOT DEFINED OPENSSL_ROOT_DIR)
    set(OPENSSL_ROOT_DIR "C:/Qt/Tools/OpenSSLv3/Win_x64")
endif()

# 如果未指定，默认在 Windows 上使用静态SSL
if(WIN32 AND NOT DEFINED EASYSSL_STATIC_SSL)
    set(EASYSSL_STATIC_SSL ON CACHE BOOL "Use static SSL on Windows by default")
endif()

list(APPEND CMAKE_FIND_ROOT_PATH "$ENV{OPENSSL_ROOT_DIR}")
list(APPEND CMAKE_FIND_ROOT_PATH "${OPENSSL_ROOT_DIR}")
set(ENV{OPENSSL_ROOT_DIR} "${OPENSSL_ROOT_DIR}")

find_package(OpenSSL 3.0 REQUIRED)

file(GLOB_RECURSE SOURCE_CPP
    "src/*.cpp"
    "src/*.h"
)

if (${QT_VERSION_MAJOR})
    file(GLOB_RECURSE SOURCE_QRC
        "*.qrc"
    )

endif()

set(PUBLIC_INCUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/src/public")
set(PRIVATE_INCUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/src/private")


add_library(${CURRENT_PROJECT} STATIC ${SOURCE_CPP} ${SOURCE_QRC})

# 定义静态库宏
target_compile_definitions(${CURRENT_PROJECT} PUBLIC EASYSSL_STATIC)

target_link_libraries(${CURRENT_PROJECT} PUBLIC Qt${QT_VERSION_MAJOR}::Network Qt${QT_VERSION_MAJOR}::Core )

if (EASYSSL_STATIC_SSL)

    message("Use static ssl")
    if(WIN32)
        # Windows 上使用正确的库文件名
        target_link_libraries(${CURRENT_PROJECT} PRIVATE 
            "${OPENSSL_ROOT_DIR}/lib/libcrypto.lib" 
            "${OPENSSL_ROOT_DIR}/lib/libssl.lib")
    else()
        target_link_libraries(${CURRENT_PROJECT} PRIVATE libcrypto.a libssl.a)
    endif()
else()

    message("Use shared ssl ")
    target_link_libraries(${CURRENT_PROJECT} PRIVATE OpenSSL::Crypto OpenSSL::SSL)

    if (ANDROID)
        set(OPENSSL_ROOT_PATH "$ENV{OPENSSL_ROOT_DIR}")

        set(ANDROID_EXTRA_LIBS
            ${OPENSSL_ROOT_PATH}/lib/libcrypto_android.so
            ${OPENSSL_ROOT_PATH}/lib/libssl_android.so
        CACHE INTERNAL "")

        message(ANDROID_EXTRA_LIBS = ${ANDROID_EXTRA_LIBS})
    endif()
endif()

message("Use the OpenSSL libraries: ${OPENSSL_LIBRARIES}")

target_include_directories(${CURRENT_PROJECT} PUBLIC ${PUBLIC_INCUDE_DIR})
target_include_directories(${CURRENT_PROJECT} PRIVATE ${PRIVATE_INCUDE_DIR})

# 显式添加 OpenSSL 包含目录
if(WIN32 AND OPENSSL_ROOT_DIR)
    target_include_directories(${CURRENT_PROJECT} PRIVATE "${OPENSSL_ROOT_DIR}/include")
endif()

set(LANGS ${CMAKE_CURRENT_SOURCE_DIR}/languages/en.ts)


prepareQM(${CURRENT_PROJECT} ${CMAKE_CURRENT_SOURCE_DIR} "${LANGS}")

set(QML_IMPORT_PATH ${QML_IMPORT_PATH} "${CMAKE_CURRENT_SOURCE_DIR}/src" CACHE STRING "" FORCE)

set(global_file "${CMAKE_CURRENT_SOURCE_DIR}/src/public/easyssl/global.h")
configure_file("${global_file}.in" ${global_file} @ONLY)
