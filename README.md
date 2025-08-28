# DAW Dan

DAW Dan is an experimental digital audio workstation prototype written in C++ using the [JUCE](https://juce.com/) framework.

## Building

Ensure a C++17 compiler and [CMake](https://cmake.org/) 3.15+ are installed. The build uses CMake's `FetchContent` to download JUCE, so internet access is required for the first configure step.

```bash
cmake -S . -B build
cmake --build build
```

The generated executable will appear under `build/DAWDan_artefacts/` for the selected platform and configuration.
