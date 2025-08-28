cmake_minimum_required(VERSION 3.15)

project(DAWDan VERSION 0.1.0)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)

FetchContent_Declare(
  JUCE
  GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
  GIT_TAG origin/master
)
FetchContent_MakeAvailable(JUCE)

juce_add_gui_app(DAWDan
    PRODUCT_NAME "DAW Dan"
)

juce_generate_juce_header(DAWDan)

target_sources(DAWDan PRIVATE
    src/Main.cpp
    src/MainComponent.cpp
)

target_compile_definitions(DAWDan
    PRIVATE
        JUCE_APPLICATION_NAME_STRING="$<TARGET_PROPERTY:DAWDan,JUCE_PRODUCT_NAME>"
        JUCE_APPLICATION_VERSION_STRING="$<TARGET_PROPERTY:DAWDan,JUCE_VERSION>"
)

target_link_libraries(DAWDan PRIVATE
    juce::juce_audio_utils
)
