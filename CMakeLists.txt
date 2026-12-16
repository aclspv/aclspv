cmake_minimum_required(VERSION 3.10)
enable_testing()

project(aclspv VERSION 0)

set(ae2f_ProjRoot ${CMAKE_CURRENT_SOURCE_DIR} CACHE STRING "Tree root for project")
set(ae2f_BinRoot ${CMAKE_CURRENT_BINARY_DIR} CACHE STRING "Tree root for project")
set(ae2f_submod  .submod CACHE STRING "Relative path to submodule (subdirectory)")
set(ae2f_host "https://talkischeap.work.gd" CACHE STRING "Default git host for fetching.")

set(ae2f_CoreScript_Wh ${ae2f_ProjRoot}/${ae2f_submod}/ae2f/CoreScript)
if(NOT EXISTS ${ae2f_CoreScript_Wh})
	execute_process(
		COMMAND git clone ${ae2f_host}/ae2f/CoreScript
		${ae2f_CoreScript_Wh} --depth 1
		RESULT_VARIABLE ae2f_CoreScript_clone_result
		)
	if(ae2f_CoreScript_clone_result)
		message(FATAL_ERROR "failed to clone CoreScript into ${ae2f_CoreScript_Wh}: ${ae2f_CoreScript_clone_result}")
	endif()
else()
	# `ae2f_host` is the server URL: the checkout is what a working directory takes.
	execute_process(
		WORKING_DIRECTORY ${ae2f_CoreScript_Wh}
		COMMAND git pull
		RESULT_VARIABLE ae2f_CoreScript_pull_result
		)
	# a failed pull is not fatal: the existing checkout may be all this build
	# needs, and an offline configure should still work.
	if(ae2f_CoreScript_pull_result)
		message(WARNING "git pull in ${ae2f_CoreScript_Wh} failed (${ae2f_CoreScript_pull_result}); using the existing checkout")
	endif()
endif()

add_subdirectory(${ae2f_CoreScript_Wh} ${ae2f_BinRoot}/ae2f/CoreScript)
ae2f_CoreLibFetchX(aclspv essential master)


file(GLOB_RECURSE app app/*)
file(GLOB_RECURSE lib lib/*)

add_library(aclspv-cli ${lib})
add_executable(aclspv ${app})

target_include_directories(aclspv-cli PUBLIC inc)
target_link_libraries(aclspv PRIVATE aclspv-cli)

