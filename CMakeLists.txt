cmake_minimum_required (VERSION 3.19 FATAL_ERROR)

find_package(cetmodules)

project(mu2e-trig-config VERSION 8.16.00)

include(CetCMakeEnv)
SET(CMAKE_INSTALL_RPATH_USE_LINK_PATH TRUE)
cet_cmake_env()
cet_cmake_config()

include_directories(${CMAKE_CURRENT_SOURCE_DIR}/..)

#add_subdirectory(core)
#add_subdirectory(python)
#add_subdirectory(data)

configure_file(${CMAKE_CURRENT_SOURCE_DIR}/core/trigDigiInputsEpilog.fcl       ${CURRENT_BINARY_DIR} core/trigDigiInputsEpilog.fcl               COPYONLY)
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/core/trigFilters.fcl                ${CURRENT_BINARY_DIR} core/trigFilters.fcl                        COPYONLY)
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/core/trigProducers.fcl              ${CURRENT_BINARY_DIR} core/trigProducers.fcl                      COPYONLY)
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/core/trigRecoSequences.fcl          ${CURRENT_BINARY_DIR} core/trigRecoSequences.fcl                  COPYONLY)
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/core/trigSequences.fcl              ${CURRENT_BINARY_DIR} core/trigSequences.fcl                      COPYONLY)
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/core/trigServices.fcl               ${CURRENT_BINARY_DIR} core/trigServices.fcl                       COPYONLY)

configure_file(${CMAKE_CURRENT_SOURCE_DIR}/python/generateMenuFromJSON.py      ${CURRENT_BINARY_DIR} python/generateMenuFromJSON.py              COPYONLY)

configure_file(${CMAKE_CURRENT_SOURCE_DIR}/data/physMenu.json                  ${CURRENT_BINARY_DIR} data/physMenu.json                          COPYONLY)
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/data/extrPosMenu.json               ${CURRENT_BINARY_DIR} data/extrPosMenu.json                       COPYONLY)
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/data/noFieldMenu.json               ${CURRENT_BINARY_DIR} data/noFieldMenu.json                       COPYONLY)
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/data/commissioningMenu.json         ${CURRENT_BINARY_DIR} data/commissioningMenu.json                 COPYONLY)

install_fhicl(SUBDIRS core SUBDIRNAME mu2e-trig-config/core)
install_fhicl(SUBDIRS core/producers SUBDIRNAME mu2e-trig-config/core/producers)
install_fhicl(SUBDIRS core/filters   SUBDIRNAME mu2e-trig-config/core/filters)
install_fhicl(SUBDIRS core/conditions SUBDIRNAME mu2e-trig-config/core/conditions)

install(DIRECTORY data DESTINATION ${CMAKE_INSTALL_DATAROOTDIR})
install(DIRECTORY python DESTINATION .)

cet_script(python/generateMenuFromJSON.py)

# generate fcl files from menu files in the repo, and install in fcl/mu2e-trig-config/gen
# The generator runs once at configure time, so the generated files exist when install_fhicl lists them below,
# and again at build time only when a menu file or the generator changes.
file(GLOB menuFiles CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/data/*.json)

execute_process(
    COMMAND ./genWrapper
            ${CMAKE_BINARY_DIR}/gen
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/python
    RESULT_VARIABLE generateMenuResult
)
if(NOT generateMenuResult EQUAL 0)
    message(FATAL_ERROR "generateMenuFromJSON.py failed (${generateMenuResult})")
endif()

file(GLOB generatedFclFiles ${CMAKE_BINARY_DIR}/gen/*.fcl)
if(NOT generatedFclFiles)
    message(FATAL_ERROR "generateMenuFromJSON.py wrote no fcl files to ${CMAKE_BINARY_DIR}/gen")
endif()

add_custom_command(
    OUTPUT ${generatedFclFiles}
    COMMAND ./genWrapper
            ${CMAKE_BINARY_DIR}/gen
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/python
    DEPENDS ${menuFiles}
            ${CMAKE_CURRENT_SOURCE_DIR}/python/generateMenuFromJSON.py
            ${CMAKE_CURRENT_SOURCE_DIR}/python/genWrapper
    COMMENT "Running generateMenuFromJSON.py"
)

add_custom_target(
    generateMenuFromJSON
    ALL
    DEPENDS ${generatedFclFiles}
  )
install_fhicl(SUBDIRS ${CMAKE_BINARY_DIR}/gen   SUBDIRNAME mu2e-trig-config/gen)
