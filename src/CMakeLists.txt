# 需求的最低CMake版本
cmake_minimum_required(VERSION 3.12)

# 本工程名称
project(Test1)

# C++版本
set(CMAKE_CXX_STANDARD 17)

# 把需要拷贝的资源路径都放到ASSETS里
file(GLOB ASSETS "./images")

# 把ASSETS指代的目录集合的内容，都拷贝到可执行文件目录下
file(COPY ${ASSETS} DESTINATION ${CMAKE_BINARY_DIR})

# 将funcs文件夹纳入到编译系统
#add_subdirectory(funcs)

# 搜索所有的cpp，加入SRCS变量中
aux_source_directory(. SRCS)

# 本工程所有的cpp文件编译链接,生成exe
add_executable(softRenderer ${SRCS})
#add_executable(softRenderer "main.cpp")

# 将funcs.lib链接入softRenderer
#target_link_libraries(softRenderer funcs)


