**Why use 19.1 in the following codes?**

src/CMakeLists.txt

    elseif (${CMAKE_CXX_COMPILER_VERSION} VERSION_GREATER 18 AND ${CMAKE_CXX_COMPILER_VERSION} VERSION_LESS 19) # Visual C++ 2013
        set_target_properties(yage PROPERTIES OUTPUT_NAME_DEBUG yagevc12d)
        set_target_properties(yage PROPERTIES OUTPUT_NAME_RELEASE yagevc12)
    elseif (${CMAKE_CXX_COMPILER_VERSION} VERSION_GREATER 19 AND ${CMAKE_CXX_COMPILER_VERSION} VERSION_LESS 19.1) # Visual C++ 2015
        set_target_properties(yage PROPERTIES OUTPUT_NAME_DEBUG yagevc14d)
        set_target_properties(yage PROPERTIES OUTPUT_NAME_RELEASE yagevc14)