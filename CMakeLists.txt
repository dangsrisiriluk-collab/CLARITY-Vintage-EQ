cmake_minimum_required(VERSION 3.22)
project(ClarityVintageEQ VERSION 2.4.0)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(NOT DEFINED JUCE_DIR)
    message(FATAL_ERROR "Set JUCE_DIR to your JUCE checkout, e.g. -DJUCE_DIR=/path/to/JUCE")
endif()
add_subdirectory(${JUCE_DIR} JUCE)

set(CLARITY_SOURCES Source/PluginProcessor.cpp Source/PluginEditor.cpp)

juce_add_plugin(ClarityVintageEQ
    COMPANY_NAME "Clarity Audio"
    BUNDLE_ID "com.clarityaudio.clarityvintageeq"
    PLUGIN_MANUFACTURER_CODE Clry
    PLUGIN_CODE CvE2
    FORMATS VST3
    PRODUCT_NAME "Clarity Vintage EQ"
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE
    COPY_PLUGIN_AFTER_BUILD TRUE
    VST3_CATEGORIES EQ
)
target_sources(ClarityVintageEQ PRIVATE ${CLARITY_SOURCES})
target_compile_definitions(ClarityVintageEQ PRIVATE JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0 JUCE_VST3_CAN_REPLACE_VST2=0)
target_link_libraries(ClarityVintageEQ PRIVATE juce::juce_audio_utils juce::juce_dsp juce::juce_gui_extra)

if(DEFINED AAX_SDK_PATH AND EXISTS "${AAX_SDK_PATH}")
    juce_set_aax_sdk_path(${AAX_SDK_PATH})
    juce_add_plugin(ClarityVintageEQAAX
        COMPANY_NAME "Clarity Audio"
        BUNDLE_ID "com.clarityaudio.clarityvintageeq"
        PLUGIN_MANUFACTURER_CODE Clry
        PLUGIN_CODE CvE2
        FORMATS AAX
        PRODUCT_NAME "Clarity Vintage EQ"
        IS_SYNTH FALSE
        NEEDS_MIDI_INPUT FALSE
        NEEDS_MIDI_OUTPUT FALSE
        IS_MIDI_EFFECT FALSE
        EDITOR_WANTS_KEYBOARD_FOCUS FALSE
        COPY_PLUGIN_AFTER_BUILD TRUE
    )
    target_sources(ClarityVintageEQAAX PRIVATE ${CLARITY_SOURCES})
    target_compile_definitions(ClarityVintageEQAAX PRIVATE JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0 JUCE_VST3_CAN_REPLACE_VST2=0)
    target_link_libraries(ClarityVintageEQAAX PRIVATE juce::juce_audio_utils juce::juce_dsp juce::juce_gui_extra)
endif()
