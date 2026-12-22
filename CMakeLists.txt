cmake_minimum_required(VERSION 3.18)
project(ArmyOfTwo40thDayRePort VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

option(BUILD_ANDROID "Build native Android ARM64 (Mali / Snapdragon)" ON)
option(BUILD_IOS "Build unsigned iOS Metal package" OFF)

message(STATUS "Configuring ArmyOfTwo-40thDay-RePort (PS3 DNS, Android & iOS)...")
