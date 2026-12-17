cmake_minimum_required(VERSION 3.15)
project(TurbineCore VERSION 1.0.0)

# Find JUCE (Assumes JUCE is installed or available in your environment)
find_package(JUCE REQUIRED)

# Create the plugin target
juce_add_plugin(TurbineCore
    COMPANY_NAME "DrKryovak"
    PLUGIN_MANUFACTURER_CODE DrKr
    PLUGIN_CODE TrbC
    FORMATS VST3
    PRODUCT_NAME "TurbineCore"
)

# Add source files
target_sources(TurbineCore
    PRIVATE
        Source/Processor.cpp
        Source/Editor.h
)

# Include directories
target_include_directories(TurbineCore
    PRIVATE
        Source
)

# Link JUCE modules
target_link_libraries(TurbineCore
    PRIVATE
        juce::juce_audio_utils
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags
)
