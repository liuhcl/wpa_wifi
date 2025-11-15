cmake_minimum_required(VERSION 3.10)
project(wifiConnect)

set(CMAKE_C_COMPILER /usr/bin/aarch64-linux-gnu-gcc)

add_executable(wifiConnect wifi_connect.c wpa/wpa_ctrl.c wpa/os_unix.c)

target_include_directories(wifiConnect PUBLIC "wpa")
target_link_libraries(wifiConnect pthread)
