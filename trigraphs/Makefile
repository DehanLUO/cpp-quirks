# Makefile for cpp-quirks / trigraphs demo

.PHONY: all build clean run help

BUILD_DIR := build

all: run

build:
	cmake -S . -B$(BUILD_DIR)
	cmake --build $(BUILD_DIR)

run: build
	@echo ""
	@echo "=== C++ Trigraphs Quirk Demo ==="
	@echo "Unexpected behavior (C++14, trigraphs enabled):"
	@./$(BUILD_DIR)/quirk
	@echo ""
	@echo "Expected behavior (C++17, trigraphs removed):"
	@./$(BUILD_DIR)/expected

clean:
	rm -rf $(BUILD_DIR)

help:
	@echo "Usage:"
	@echo "  make        # build and run demo"
	@echo "  make build  # just build"
	@echo "  make run    # build and run"
	@echo "  make clean  # remove build artifacts"
