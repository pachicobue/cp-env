WORKSPACE_DIR := $(abspath $(addprefix $(dir $(lastword ${MAKEFILE_LIST})), /..))
LIB_DIR := ${WORKSPACE_DIR}/lib
BUILD_DIR := ${WORKSPACE_DIR}/build
$(shell mkdir -p ${BUILD_DIR})
#====================================================================================
# Source files
SRC ?= main.cpp
BASE := $(basename $(notdir ${SRC}))
SRC_GI ?= ${BASE}_gi.cpp
SRC_GO ?= ${BASE}_go.cpp
SRC_JUDGE ?= ${BASE}_judge.cpp
# Exe
DEBUG_EXE := ${BUILD_DIR}/${BASE}_debug.exe
RELEASE_EXE := ${BUILD_DIR}/${BASE}_release.exe
GI_EXE := ${BUILD_DIR}/${BASE}_gi.exe
GO_EXE := ${BUILD_DIR}/${BASE}_go.exe
JUDGE_EXE := ${BUILD_DIR}/${BASE}_judge.exe
# Bundle
BUNDLED := ${BUILD_DIR}/${BASE}_bundled.cpp
# Command config
CXX := clang++
FLAGS := -std=gnu++20 -Wall -Wextra -I${LIB_DIR}/algolib/src -I${LIB_DIR}/ac-library
DEBUG_FLAGS := -g3 -fsanitize=undefined,address -fno-omit-frame-pointer -DHOGEPACHI
RELEASE_FLAGS := -O2 -DHOGEPACHI
BUNDLE := cpp_bundle

.PHONY: bd br gi go judge e
bd: ${DEBUG_EXE}
br: ${RELEASE_EXE}
gi: ${GI_EXE}
go: ${GO_EXE}
judge: ${JUDGE_EXE}
e: ${BUNDLED}

${DEBUG_EXE}: ${SRC}
	${CXX} $< -o $@ ${FLAGS} ${DEBUG_FLAGS}
${RELEASE_EXE}: ${SRC}
	${CXX} $< -o $@ ${FLAGS} ${RELEASE_FLAGS}
${GI_EXE}: ${SRC_GI}
	${CXX} $< -o $@ ${FLAGS} ${RELEASE_FLAGS}
${GO_EXE}: ${SRC_GO}
	${CXX} $< -o $@ ${FLAGS} ${RELEASE_FLAGS}
${JUDGE_EXE}: ${SRC_JUDGE}
	${CXX} $< -o $@ ${FLAGS} ${RELEASE_FLAGS}

${BUNDLED}: ${SRC}
	${BUNDLE} $< -o $@ -- ${FLAGS}
