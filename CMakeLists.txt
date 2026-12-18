# Copyright (C) 2026 dalmurii
# SPDX-License-Identifier: GPL-3.0-or-later
#
# This file is part of aclspv.
#
# aclspv is free software: you can redistribute it and/or modify it under the
# terms of the GNU General Public License as published by the Free Software
# Foundation, either version 3 of the License, or (at your option) any later
# version.
#
# aclspv is distributed in the hope that it will be useful, but WITHOUT ANY
# WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
# FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more
# details.
#
# You should have received a copy of the GNU General Public License along
# with aclspv.  If not, see <https://www.gnu.org/licenses/>.

cmake_minimum_required(VERSION 3.10)
enable_testing()

project(aclspv::aclspv VERSION 0)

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

if(NOT TARGET ae2f::CoreScript)
	add_subdirectory(${ae2f_CoreScript_Wh} ${ae2f_BinRoot}/${ae2f_submod}/ae2f/CoreScript)
endif()

ae2f_CoreLibFetch(aclspv acli master)

file(GLOB_RECURSE app ${PROJECT_SOURCE_DIR}/app/*)
add_executable(aclspv ${app})
target_link_libraries(aclspv PRIVATE aclspv::acli)
target_include_directories(aclspv PRIVATE ${PROJECT_SOURCE_DIR}/app)
