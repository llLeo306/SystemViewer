set(SEGGER_ROOT ${CMAKE_CURRENT_SOURCE_DIR})

file(GLOB SEGGER_SOURCES
    "${SEGGER_ROOT}/Config/*.c"
    "${SEGGER_ROOT}/FreeRTOS/*.c"
    "${SEGGER_ROOT}/RTT/*.c"
    "${SEGGER_ROOT}/RTT/*.S"
    "${SEGGER_ROOT}/SystemView/*.c"
)

add_library(SystemView STATIC ${SEGGER_SOURCES})

target_include_directories(SystemView PUBLIC
    ${SEGGER_ROOT}/Config
    ${SEGGER_ROOT}/FreeRTOS
    ${SEGGER_ROOT}/RTT
    ${SEGGER_ROOT}/SystemView

    ${CMAKE_SOURCE_DIR}/Middlewares/Third_Party/FreeRTOS/Source/include

    ${CMAKE_SOURCE_DIR}/Middlewares/Third_Party/FreeRTOS/Source/portable/GCC/ARM_CM4F

    ${CMAKE_SOURCE_DIR}/Core/Inc
)
