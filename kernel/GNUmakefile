# Nuke built-in rules.
.SUFFIXES:

# Delete the target of a failed recipe.
.DELETE_ON_ERROR:

# GNU make before 3.81 takes this for an undefined variable.
ifeq ($(or yes),)
    $(error GNU make 3.81 or later is required)
endif

# This is the name that our final executable will have.
# Change as needed.
override OUTPUT := kernel

# Target architecture to build for. Default to x86_64.
ARCH := x86_64

# Install prefix; /usr/local is a good, standard default pick.
PREFIX := /usr/local

# User controllable staging directory to install under. We set none by default.
DESTDIR :=

# The goals to make: those given, as make itself records them, or else the
# default one.
override GOALS := $(if $(filter default,$(origin MAKECMDGOALS)),$(MAKECMDGOALS),all)

# Check if the architecture is supported, unless only running distclean,
# which does not use it.
ifneq ($(filter-out distclean,$(GOALS)),)
    ifeq ($(filter $(ARCH),aarch64 loongarch64 riscv64 x86_64),)
        $(error Architecture $(ARCH) not supported)
    endif
endif

# User controllable toolchain and toolchain prefix.
TOOLCHAIN :=
TOOLCHAIN_PREFIX :=
ifneq ($(TOOLCHAIN),)
    ifeq ($(TOOLCHAIN_PREFIX),)
        TOOLCHAIN_PREFIX := $(TOOLCHAIN)-
    endif
endif

# User controllable C and C++ compiler commands.
ifneq ($(TOOLCHAIN_PREFIX),)
    CC := $(TOOLCHAIN_PREFIX)gcc
    CXX := $(TOOLCHAIN_PREFIX)g++
else
    CC := cc
    CXX := c++
endif

# Defaults overrides for variables if using "llvm" as toolchain.
ifeq ($(TOOLCHAIN),llvm)
    CC := clang
    CXX := clang++
endif

# User controllable C flags.
CFLAGS := -g -O2 -pipe

# User controllable C++ flags. We default to same as C flags.
CXXFLAGS := $(CFLAGS)

# User controllable C/C++ preprocessor flags. We set none by default.
CPPFLAGS :=

ifeq ($(ARCH),x86_64)
    # User controllable nasm flags.
    NASMFLAGS := -g
endif

# User controllable linker flags. We set none by default.
LDFLAGS :=

# The goals other than cleaning and uninstalling, which need neither the
# dependencies nor a toolchain.
override BUILD_GOALS := $(filter-out clean distclean uninstall,$(GOALS))

# Ensure the dependencies have been obtained, and set up the toolchain
# helper, which makes Clang target the architecture.
ifneq ($(BUILD_GOALS),)
    ifeq ($(wildcard .deps-obtained),)
        $(error Please run the ./get-deps script first)
    endif
    override TCH_DRIVERS := CC CXX
    override TCH_ARCH := $(ARCH)
    override TCH_CLANG_TARGET := $(ARCH)-unknown-none-elf
    # The oldest versions that the build and its dependencies work with.
    override TCH_MIN_GCC := 4.8
    override TCH_MIN_CLANG := 6
    override TCH_MIN_LLD := 6
    override TCH_CROSS_HINT := use TOOLCHAIN=llvm or a cross compiler for $(ARCH) with TOOLCHAIN_PREFIX
    include gmake-toolchain-helper/init.mk
endif

# Internal flags shared by both C and C++ compilers.
override SHARED_FLAGS := \
    -ffreestanding \
    -fno-builtin \
    -fno-asynchronous-unwind-tables \
    -fno-unwind-tables \
    -fno-common \
    -fno-strict-aliasing \
    -fno-stack-protector \
    -fno-stack-check \
    -fno-PIC \
    -ffunction-sections \
    -fdata-sections

# Internal C flags that should not be changed by the user. The standard
# comes before the checks below, so that a compiler too old for it is
# caught there rather than when the first source file is built.
override CFLAGS += \
    -Wall \
    -Wextra \
    -std=gnu11 \
    -fno-exceptions

# Internal C++ flags that should not be changed by the user.
override CXXFLAGS += \
    -Wall \
    -Wextra \
    -std=gnu++20 \
    -fno-exceptions \
    -fno-rtti

# Internal C/C++ preprocessor flags that should not be changed by the user.
override CPPFLAGS_C := \
    -nostdinc \
    -I src \
    -I limine-protocol/include \
    -isystem freestanding-c-hdrs/include \
    $(CPPFLAGS) \
    -MD \
    -MP

# Internal C++ only preprocessor flags.
override CPPFLAGS_CXX := \
    $(CPPFLAGS_C) \
    -isystem freestanding-cxx-hdrs/include

ifeq ($(ARCH),x86_64)
    # Internal nasm flags that should not be changed by the user.
    override NASMFLAGS := \
        $(patsubst -g,-g -F dwarf,$(NASMFLAGS)) \
        -i src/ \
        -Wall
endif

# Always ask for a build ID, naming its style, as compilers and linkers
# differ on both. Comes before LDFLAGS, which can override it.
override LDFLAGS := \
    -Wl,--build-id=sha1 \
    $(LDFLAGS)

# Internal linker flags that should not be changed by the user.
override LDFLAGS += \
    -nostdlib \
    -static \
    -Wl,-z,max-page-size=0x1000 \
    -Wl,-z,noexecstack \
    -Wl,--gc-sections \
    -Wl,-T,linker-scripts/$(ARCH).lds

# Architecture specific internal flags, and the macro that compilers define
# for the architecture, which the toolchain helper checks for, with those of
# the flags that pick it.
ifeq ($(ARCH),x86_64)
    override SHARED_FLAGS += \
        -m64 \
        -march=x86-64 \
        -mno-80387 \
        -mno-mmx \
        -mno-sse \
        -mno-red-zone \
        -mcmodel=kernel
    override LDFLAGS += \
        -Wl,-m,elf_x86_64
    override NASMFLAGS := \
        -f elf64 \
        $(NASMFLAGS)
    override TCH_TARGET_MACRO := __x86_64__
    override TCH_TARGET_FLAGS := -m64
endif
ifeq ($(ARCH),aarch64)
    override SHARED_FLAGS += \
        -mcpu=generic \
        -march=armv8-a+nofp+nosimd \
        -mlittle-endian \
        -mcmodel=small
    override LDFLAGS += \
        -Wl,-m,aarch64elf
    override TCH_TARGET_MACRO := __aarch64__
endif
ifeq ($(ARCH),riscv64)
    override TCH_TARGET_FLAGS := -mabi=lp64 -march=rv64imac
    ifneq ($(BUILD_GOALS),)
        # Compilers reject this ISA with control flow protection on.
        override CFLAGS += $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-fcf-protection=none)
        override CXXFLAGS += $(call TCH_DRIVER_HAS_COMPILE_FLAG,CXX,-fcf-protection=none)
        # Name Zicsr and Zifencei only if the compilers know them, as older
        # ones have them in the base ISA. The whole compile is checked, as the
        # flag is not always named when an instruction set is rejected.
        override CFLAGS += \
            $(or $(call TCH_DRIVER_COMPILES_WITH,CC,-mabi=lp64 -march=rv64imac_zicsr_zifencei),$(TCH_TARGET_FLAGS))
        override CXXFLAGS += \
            $(or $(call TCH_DRIVER_COMPILES_WITH,CXX,-mabi=lp64 -march=rv64imac_zicsr_zifencei),$(TCH_TARGET_FLAGS))
    endif
    override LDFLAGS += \
        -Wl,-m,elf64lriscv
    override TCH_TARGET_MACRO := __riscv_xlen=64
    # LLD 9 misaligns code that is left to linker relaxation to align.
    override TCH_MIN_LLD := 10
endif
ifeq ($(ARCH),loongarch64)
    # -msoft-float, unlike -mfpu=none, also overrides a -mdouble-float or
    # -msingle-float in the user flags, which take effect wherever they appear.
    override SHARED_FLAGS += \
        -mabi=lp64s \
        -march=loongarch64 \
        -msoft-float
    override LDFLAGS += \
        -Wl,-m,elf64loongarch
    override TCH_TARGET_MACRO := __loongarch_grlen=64
endif

# Add the shared flags to the C and C++ flags, now that they are complete.
override CFLAGS += \
    $(SHARED_FLAGS)
override CXXFLAGS += \
    $(SHARED_FLAGS)

# Check the toolchain, and add the flags that depend on it, for the goals that
# build something.
ifneq ($(BUILD_GOALS),)
    # Check the toolchain with the internal flags, which also makes Clang link
    # with LLD unless LDFLAGS picks another linker.
    include gmake-toolchain-helper/check.mk

    # Flags that depend on the toolchain, for each compiler, as the two can be
    # different toolchains.
    override CFLAGS += $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-fno-stack-clash-protection)
    override CXXFLAGS += $(call TCH_DRIVER_HAS_COMPILE_FLAG,CXX,-fno-stack-clash-protection)

    # Architecture specific flags that depend on the toolchain.
    ifeq ($(ARCH),x86_64)
        override CFLAGS += $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-fcf-protection=none)
        override CXXFLAGS += $(call TCH_DRIVER_HAS_COMPILE_FLAG,CXX,-fcf-protection=none)
    endif
    ifeq ($(ARCH),aarch64)
        override CFLAGS += $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-mbranch-protection=none)
        override CXXFLAGS += $(call TCH_DRIVER_HAS_COMPILE_FLAG,CXX,-mbranch-protection=none)
        # Clang does not take this ABI name.
        ifneq ($(TCH_CC_IS_CLANG),1)
            override CFLAGS += $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-mabi=lp64)
        endif
        ifneq ($(TCH_CXX_IS_CLANG),1)
            override CXXFLAGS += $(call TCH_DRIVER_HAS_COMPILE_FLAG,CXX,-mabi=lp64)
        endif
        # Only the linker can work around Cortex-A53 erratum 843419.
        override LDFLAGS += \
            -Wl,--fix-cortex-a53-843419
    endif
    ifeq ($(ARCH),riscv64)
        # Clang called this code model "small" before the ISA's own name.
        override CFLAGS += \
            $(or $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-mcmodel=medlow),$(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-mcmodel=small))
        override CXXFLAGS += \
            $(or $(call TCH_DRIVER_HAS_COMPILE_FLAG,CXX,-mcmodel=medlow),$(call TCH_DRIVER_HAS_COMPILE_FLAG,CXX,-mcmodel=small))
        # Many cores trap unaligned accesses for the firmware to emulate.
        # Compilers without the flag never make them.
        override CFLAGS += $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-mstrict-align)
        override CXXFLAGS += $(call TCH_DRIVER_HAS_COMPILE_FLAG,CXX,-mstrict-align)
        # Keep linker relaxation away from gp, which nothing sets up. Linkers
        # without the flag only use gp if the script defines __global_pointer$.
        override LDFLAGS += \
            $(call TCH_LINKER_HAS_FLAG,--no-relax-gp)
    endif
    ifeq ($(ARCH),loongarch64)
        # Clang 16 takes the soft float flags but still records the double
        # float ABI, which no linker mixes with soft float objects, so read
        # the ABI out of the ELF header each compiler writes. LTO is turned
        # off for the check, as it would write bitcode with no such header.
        ifeq ($(TCH_CC_IS_CLANG),1)
            override CC_FLOAT_ABI := $(shell $(call TCH_COMPILE,CC,-fno-lto -c -o -) | od -A n -t x1 -j 48 -N 1 2>/dev/null)
            ifneq ($(filter-out %1,$(CC_FLOAT_ABI)),)
                $(error The C compiler does not record the soft float ABI)
            endif
        endif
        ifeq ($(TCH_CXX_IS_CLANG),1)
            override CXX_FLOAT_ABI := $(shell $(call TCH_COMPILE,CXX,-fno-lto -c -o -) | od -A n -t x1 -j 48 -N 1 2>/dev/null)
            ifneq ($(filter-out %1,$(CXX_FLOAT_ABI)),)
                $(error The C++ compiler does not record the soft float ABI)
            endif
        endif
        # Do not go through the GOT for external symbols where compilers can
        # help it. Clang had its flag before the architecture existed.
        ifeq ($(TCH_CC_IS_CLANG),1)
            override CFLAGS += \
                -fdirect-access-external-data
        else
            override CFLAGS += \
                $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-mdirect-extern-access)
        endif
        ifeq ($(TCH_CXX_IS_CLANG),1)
            override CXXFLAGS += \
                -fdirect-access-external-data
        else
            override CXXFLAGS += \
                $(call TCH_DRIVER_HAS_COMPILE_FLAG,CXX,-mdirect-extern-access)
        endif
        # Clang called this code model "small" before the ISA's own name.
        override CFLAGS += \
            $(or $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-mcmodel=normal),$(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-mcmodel=small))
        override CXXFLAGS += \
            $(or $(call TCH_DRIVER_HAS_COMPILE_FLAG,CXX,-mcmodel=normal),$(call TCH_DRIVER_HAS_COMPILE_FLAG,CXX,-mcmodel=small))
        # Some Clangs do not record the LoongArch ABI in LTO objects, so pass
        # it to LTO if the IR does not record it.
        override CC_LTO_HAS_ABI := $(if $(filter 11,$(TCH_CC_IS_CLANG)$(TCH_CC_LTO)),$(shell ! $(call TCH_COMPILE,CC,-S -emit-llvm -o -) | grep -q target-abi; echo $$?),1)
        override CXX_LTO_HAS_ABI := $(if $(filter 11,$(TCH_CXX_IS_CLANG)$(TCH_CXX_LTO)),$(shell ! $(call TCH_COMPILE,CXX,-S -emit-llvm -o -) | grep -q target-abi; echo $$?),1)

        ifneq ($(CC_LTO_HAS_ABI)$(CXX_LTO_HAS_ABI),11)
            override LDFLAGS += \
                -Wl,-plugin-opt=-target-abi=lp64s
        endif
    endif

    # Some compilers link static PIEs even when asked for -static, so pass
    # them -no-pie when linking if they support it, and tell the linker as
    # well, as the compiler does not always pass this on.
    override LDFLAGS += \
        $(call TCH_DRIVER_HAS_LINK_FLAG,-no-pie)
    override LDFLAGS += \
        $(call TCH_LINKER_HAS_FLAG,-no-pie)

    # Check that the linker links correctly, now that the flags are final.
    include gmake-toolchain-helper/link.mk
endif

# Use "find" to glob all *.c, *.cpp, *.S, and *.asm files in the tree
# (except the src/arch/* directories, as those are gonna be added
# in the next step).
override SRCFILES := $(shell find -L src freestanding-lgrt/src -type f ! -path 'src/arch/*' 2>/dev/null | LC_ALL=C sort)
# Add architecture specific files, if they exist.
override SRCFILES += $(shell find -L src/arch/$(ARCH) -type f 2>/dev/null | LC_ALL=C sort)
# Obtain the object and header dependencies file names.
override CFILES := $(filter %.c,$(SRCFILES))
override CXXFILES := $(filter %.cpp,$(SRCFILES))
override ASFILES := $(filter %.S,$(SRCFILES))
override OBJ := $(addprefix obj-$(ARCH)/,$(CFILES:.c=.c.o) $(CXXFILES:.cpp=.cpp.o) $(ASFILES:.S=.S.o))
override HEADER_DEPS := $(addprefix obj-$(ARCH)/,$(CFILES:.c=.c.d) $(CXXFILES:.cpp=.cpp.d) $(ASFILES:.S=.S.d))
ifeq ($(ARCH),x86_64)
override NASMFILES := $(filter %.asm,$(SRCFILES))
override OBJ += $(addprefix obj-$(ARCH)/,$(NASMFILES:.asm=.asm.o))
override HEADER_DEPS += $(addprefix obj-$(ARCH)/,$(NASMFILES:.asm=.asm.d))
endif

# Default target. This must come first, before header dependencies.
.PHONY: all
all: bin-$(ARCH)/$(OUTPUT)

# Include header dependencies.
-include $(HEADER_DEPS)

# Each kind of file depends on records of the variables it is built with,
# named after them, which the toolchain helper remakes when they change.
override TCH_RECORDS := $(addprefix obj-$(ARCH)/,CC CXX CFLAGS CXXFLAGS CPPFLAGS LDFLAGS OBJ)
ifeq ($(ARCH),x86_64)
override TCH_RECORDS += obj-$(ARCH)/NASMFLAGS
endif
ifneq ($(BUILD_GOALS),)
    include gmake-toolchain-helper/records.mk
endif

# Link rules for the final executable.
bin-$(ARCH)/$(OUTPUT): GNUmakefile obj-$(ARCH)/CXX obj-$(ARCH)/CXXFLAGS obj-$(ARCH)/LDFLAGS obj-$(ARCH)/OBJ linker-scripts/$(ARCH).lds $(OBJ)
	mkdir -p "$(dir $@)"
	$(CXX) $(CXXFLAGS) $(LDFLAGS) $(OBJ) -o $@

# The compilers may emit calls to the memory functions and the compiler
# runtime that LTO does not account for, so never build those with LTO.
obj-$(ARCH)/src/memory.cpp.o: override CXXFLAGS += -fno-lto
obj-$(ARCH)/freestanding-lgrt/src/freestanding-lgrt.c.o: override CFLAGS += -fno-lto

# Compilation rules for *.c files.
obj-$(ARCH)/%.c.o: %.c GNUmakefile obj-$(ARCH)/CC obj-$(ARCH)/CFLAGS obj-$(ARCH)/CPPFLAGS
	mkdir -p "$(dir $@)"
	$(CC) $(CFLAGS) $(CPPFLAGS_C) -c $< -o $@

# Compilation rules for *.cpp files.
obj-$(ARCH)/%.cpp.o: %.cpp GNUmakefile obj-$(ARCH)/CXX obj-$(ARCH)/CXXFLAGS obj-$(ARCH)/CPPFLAGS
	mkdir -p "$(dir $@)"
	$(CXX) $(CXXFLAGS) $(CPPFLAGS_CXX) -c $< -o $@

# Compilation rules for *.S files.
obj-$(ARCH)/%.S.o: %.S GNUmakefile obj-$(ARCH)/CC obj-$(ARCH)/CFLAGS obj-$(ARCH)/CPPFLAGS
	mkdir -p "$(dir $@)"
	$(CC) $(CFLAGS) $(CPPFLAGS_C) -c $< -o $@

ifeq ($(ARCH),x86_64)
# Compilation rules for *.asm (nasm) files.
obj-$(ARCH)/%.asm.o: %.asm GNUmakefile obj-$(ARCH)/NASMFLAGS
	mkdir -p "$(dir $@)"
	nasm $(NASMFLAGS) -MD $(@:.o=.d) -MP $< -o $@
endif

# Remove object files and the final executable.
.PHONY: clean
clean:
	rm -rf bin-$(ARCH) obj-$(ARCH)

# Remove everything built and generated including downloaded dependencies.
.PHONY: distclean
distclean:
	rm -rf bin-* obj-* .deps-obtained .cache compile_commands.json freestanding-c-hdrs freestanding-cxx-hdrs freestanding-lgrt gmake-toolchain-helper limine-protocol

# Install the final built executable to its final on-root location. Not
# install(1), which takes other arguments on illumos and Solaris.
.PHONY: install
install: all
	mkdir -p "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)"
	cp bin-$(ARCH)/$(OUTPUT) "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)/$(OUTPUT)-$(ARCH)"
	chmod 644 "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)/$(OUTPUT)-$(ARCH)"

# Try to undo whatever the "install" target did.
.PHONY: uninstall
uninstall:
	rm -f "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)/$(OUTPUT)-$(ARCH)"
	rmdir "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)" 2>/dev/null || :
