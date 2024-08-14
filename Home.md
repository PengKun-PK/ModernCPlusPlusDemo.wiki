ModernCPlusPlusDemo
ModernCPlusPlusDemo 是一个展示现代 C++ 开发实践的项目。它旨在演示如何在 VSCode 中使用 CMake 进行 C++ 开发，并包含了多个常用的设计模式和功能实现。

主要特性
VSCode + CMake 开发环境设置
单例模式实现（懒汉式）
Google Test 集成，用于单元测试
SPDLog 日志模块集成
基于 Boost 库的状态机模板类
线程池实现
基于 C++20 标准，持续优化所有模块
项目结构
.vscode/: VSCode 配置文件
DesignModes/: 包含设计模式相关实现
MathFunctions/: 数学函数相关实现
SPDLogEx/: SPDLog 日志模块扩展
StateCharts/: 状态图相关实现
StateMachine/: 状态机相关实现
Subscriber/: 订阅者模式相关实现
TemplateClassDemo/: 模板类演示
Test/: 单元测试目录
ThreadPool/: 线程池实现
lib/: 外部库（如 Google Test）
开发环境要求
VSCode
CMake
C++ 编译器
Google Test
Boost 库
如何使用
克隆仓库：git clone --recursive https://github.com/PengKun-PK/ModernCPlusPlusDemo.git
创建构建目录：mkdir build && cd build
配置项目：cmake ..
构建项目：cmake --build . --config Debug/Release
持续更新
项目正在持续更新中，旨在展示更多的现代 C++ 特性和最佳实践。

ModernCPlusPlusDemo
ModernCPlusPlusDemo is a project showcasing modern C++ development practices. It demonstrates how to use CMake for C++ development in VSCode and includes implementations of several common design patterns and functionalities.

Key Features
VSCode + CMake development environment setup
Singleton pattern implementation (lazy initialization)
Google Test integration for unit testing
SPDLog logging module integration
Boost library-based state machine template class
Thread pool implementation
Based on C++20 standard, with continuous optimization of all modules
Project Structure
.vscode/: VSCode configuration files
DesignModes/: Contains design pattern implementations
MathFunctions/: Math-related function implementations
SPDLogEx/: SPDLog logging module extensions
StateCharts/: State chart related implementations
StateMachine/: State machine related implementations
Subscriber/: Subscriber pattern related implementations
TemplateClassDemo/: Template class demonstrations
Test/: Unit test directory
ThreadPool/: Thread pool implementation
lib/: External libraries (e.g., Google Test)
Development Environment Requirements
VSCode
CMake
C++ compiler
Google Test
Boost library
How to Use
Clone the repository: git clone --recursive https://github.com/PengKun-PK/ModernCPlusPlusDemo.git
Create a build directory: mkdir build && cd build
Configure the project: cmake ..
Build the project: cmake --build . --config Debug/Release
Continuous Updates
This project is being continuously updated to showcase more modern C++ features and best practices.