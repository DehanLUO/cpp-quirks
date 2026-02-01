# Makefile for cpp-quirks / encodings demo

.PHONY: all build clean run help

BUILD_DIR := build

all: run

build:
	CC=gcc CXX=g++ cmake -S . -B$(BUILD_DIR)
	cmake --build $(BUILD_DIR)

run: build
	@echo ""
	@echo "=== C++ Encodings Quirk Demo ==="
	@echo "Unexpected behavior (default utf-8):"
	@./$(BUILD_DIR)/quirk
	@echo ""
	@echo "Expected behavior (-finput-charset=CP936 enabled):"
	@./$(BUILD_DIR)/expected

clean:
	rm -rf $(BUILD_DIR)

help:
	@echo "Usage:"
	@echo "  make        # build and run demo"
	@echo "  make build  # just build"
	@echo "  make run    # build and run"
	@echo "  make clean  # remove build artifacts"
