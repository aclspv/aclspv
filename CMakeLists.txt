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

# ---------------------------------------------------------------------------
# aclspv::essential -- Apache-2.0 WITH LLVM-exception.
#
# This project is GPLv3. aclspv::essential keeps its own license; the LLVM
# exception is what makes linking it with GPLv3 code acceptable, so its
# notice is preserved verbatim alongside the GPLv3 text in LICENSE.
#
# The exception is located in this order:
#   1. an aclspv::essential target defined by a parent project
#   2. an installed aclspv::essential (find_package(essential))
#   3. a checkout next to this tree (${aclspv_essential_source})
#   4. a clone of ${aclspv_essential_git_repo} into ${ae2f_BinRoot}/_deps/essential
# ---------------------------------------------------------------------------
set(aclspv_essential_source    ${ae2f_ProjRoot}/../essential CACHE PATH "Path to aclspv/essential source checkout")
set(aclspv_essential_git_repo  ${ae2f_host}/aclspv/essential CACHE STRING "Repository to fetch aclspv::essential from")
set(aclspv_essential_git_tag   master CACHE STRING "Tag of aclspv::essential to fetch")
set(aclspv_essential_dir "" CACHE PATH "Resolved aclspv/essential source directory")

if(NOT TARGET aclspv::essential)
	find_package(essential QUIET)
endif()

if(NOT TARGET aclspv::essential)
	if(EXISTS ${aclspv_essential_source}/CMakeLists.txt)
		set(aclspv_essential_dir ${aclspv_essential_source})
	else()
		set(aclspv_essential_dir ${ae2f_BinRoot}/_deps/essential)
		if(NOT EXISTS ${aclspv_essential_dir}/CMakeLists.txt)
			execute_process(
				COMMAND git clone --depth 1 --branch ${aclspv_essential_git_tag}
				${aclspv_essential_git_repo} ${aclspv_essential_dir}
				RESULT_VARIABLE aclspv_essential_clone_result
				)
			if(aclspv_essential_clone_result)
				message(FATAL_ERROR "failed to fetch aclspv::essential from ${aclspv_essential_git_repo}: ${aclspv_essential_clone_result}")
			endif()
		endif()
	endif()

	add_subdirectory(${aclspv_essential_dir} ${ae2f_BinRoot}/ae2f/essential EXCLUDE_FROM_ALL)
endif()

if(NOT TARGET aclspv::essential)
	message(FATAL_ERROR "aclspv::essential target was not provided by '${aclspv_essential_dir}'")
endif()


file(GLOB_RECURSE app app/*)
file(GLOB_RECURSE lib lib/*)

add_library(aclspv-cli ${lib})
add_executable(aclspv ${app})

target_include_directories(aclspv-cli PUBLIC inc)
target_link_libraries(aclspv-cli PUBLIC aclspv::essential)
target_link_libraries(aclspv PRIVATE aclspv-cli)
