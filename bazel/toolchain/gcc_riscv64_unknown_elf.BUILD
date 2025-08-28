load("@bazel_skylib//rules/directory:directory.bzl", "directory")
load("@bazel_skylib//rules/directory:subdirectory.bzl", "subdirectory")
load("@rules_cc//cc/toolchains:tool.bzl", "cc_tool")
load("@rules_cc//cc/toolchains:tool_map.bzl", "cc_tool_map")
load("@rules_cc//cc/toolchains:args.bzl", "cc_args")
load("@rules_cc//cc/toolchains:args_list.bzl", "cc_args_list")


package(default_visibility = ["//visibility:public"])

cc_tool_map(
    name = "all_tools",
    tools = {
        "@rules_cc//cc/toolchains/actions:assembly_actions": ":asm",
        "@rules_cc//cc/toolchains/actions:c_compile": ":riscv64-unknown-elf-gcc",
        "@rules_cc//cc/toolchains/actions:cpp_compile_actions": ":riscv64-unknown-elf-g++",
        "@rules_cc//cc/toolchains/actions:link_actions": ":riscv64-unknown-elf-ld",
        "@rules_cc//cc/toolchains/actions:objcopy_embed_data": ":riscv64-unknown-elf-objcopy",
        "@rules_cc//cc/toolchains/actions:strip": ":riscv64-unknown-elf-strip",
        "@rules_cc//cc/toolchains/actions:ar_actions": ":riscv64-unknown-elf-ar",
    },
)

# TODO: https://github.com/bazelbuild/rules_cc/issues/235 - Workaround until
# Bazel has a more robust way to implement `cc_tool_map`.
alias(
    name = "asm",
    actual = ":riscv64-unknown-elf-gcc",
)

cc_tool(
    name = "riscv64-unknown-elf-ar",
    src = select({
        "@platforms//os:windows": "//:bin/riscv64-unknown-elf-ar.exe",
        "//conditions:default": "//:bin/riscv64-unknown-elf-ar",
    }),
)

cc_tool(
    name = "riscv64-unknown-elf-g++",
    src = select({
        "@platforms//os:windows": "//:bin/riscv64-unknown-elf-g++.exe",
        "//conditions:default": "//:bin/riscv64-unknown-elf-g++",
    }),
    data = glob([
        "**/*.spec",
        "**/*.specs",
        "riscv64-unknown-elf/include/**",
        "lib/gcc/riscv64-unknown-elf/*/include/**",
        "lib/gcc/riscv64-unknown-elf/*/include-fixed/**",
        "libexec/**",
    ]),
)

cc_tool(
    name = "riscv64-unknown-elf-gcc",
    src = select({
        "@platforms//os:windows": "//:bin/riscv64-unknown-elf-gcc.exe",
        "//conditions:default": "//:bin/riscv64-unknown-elf-gcc",
    }),
    data = glob([
        "**/*.spec",
        "**/*.specs",
        "riscv64-unknown-elf/include/**",
        "lib/gcc/riscv64-unknown-elf/*/include/**",
        "lib/gcc/riscv64-unknown-elf/*/include-fixed/**",
        "libexec/**",
    ]) +
    # The assembler needs to be explicitly added. Note that the path is
    # intentionally different here as `as` is called from riscv64-unknown-elf-gcc.
    # `riscv64-unknown-elf-as` will not suffice for this context.
    select({
        "@platforms//os:windows": ["//:riscv64-unknown-elf/bin/as.exe"],
        "//conditions:default": ["//:riscv64-unknown-elf/bin/as"],
    }),
)

# This tool is actually just g++ under the hood, but this specifies a
# different set of data files to pull into the sandbox at runtime.
cc_tool(
    name = "riscv64-unknown-elf-ld",
    src = select({
        "@platforms//os:windows": "//:bin/riscv64-unknown-elf-g++.exe",
        "//conditions:default": "//:bin/riscv64-unknown-elf-g++",
    }),
    data = glob([
        "**/*.a",
        "**/*.ld",
        "**/*.o",
        "**/*.spec",
        "**/*.specs",
        "**/*.so",
        "libexec/**",
    ]),
)

cc_tool(
    name = "riscv64-unknown-elf-objcopy",
    src = select({
        "@platforms//os:windows": "//:bin/riscv64-unknown-elf-objcopy.exe",
        "//conditions:default": "//:bin/riscv64-unknown-elf-objcopy",
    }),
)

cc_tool(
    name = "riscv64-unknown-elf-strip",
    src = select({
        "@platforms//os:windows": "//:bin/riscv64-unknown-elf-strip.exe",
        "//conditions:default": "//:bin/riscv64-unknown-elf-strip",
    }),
)

cc_tool(
    name = "riscv64-unknown-elf-objdump",
    src = select({
        "@platforms//os:windows": "//:bin/riscv64-unknown-elf-objdump.exe",
        "//conditions:default": "//:bin/riscv64-unknown-elf-objdump",
    }),
)

# There is not yet a well-known action type for objdump.

cc_tool(
    name = "riscv64-unknown-elf-gcov",
    src = select({
        "@platforms//os:windows": "//:bin/riscv64-unknown-elf-gcov.exe",
        "//conditions:default": "//:bin/riscv64-unknown-elf-gcov",
    }),
)

# There is not yet a well-known action type for gcov.
