# Nuke built-in rules.
.SUFFIXES:

# Delete the target of a failed recipe.
.DELETE_ON_ERROR:

# This is the name that our final executable will have.
# Change as needed.
override OUTPUT := kernel

# Target architecture to build for. Default to x86_64.
ARCH := x86_64

# Install prefix; /usr/local is a good, standard default pick.
PREFIX := /usr/local

# Check if the architecture is supported, unless only running distclean,
# which does not use it.
ifneq ($(filter-out distclean,$(or $(MAKECMDGOALS),all)),)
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

# Expand the flags given on the command line once, as the checks below
# read them while adding to them, which make cannot do on its own.
override CFLAGS := $(CFLAGS)
override CXXFLAGS := $(CXXFLAGS)

# User controllable C/C++ preprocessor flags. We set none by default.
CPPFLAGS :=

ifeq ($(ARCH),x86_64)
    # User controllable nasm flags.
    NASMFLAGS := -g
endif

# User controllable linker flags. We set none by default.
LDFLAGS :=

# Ensure the dependencies have been obtained.
ifneq ($(filter-out clean distclean,$(or $(MAKECMDGOALS),default)),)
    ifeq ($(wildcard .deps-obtained),)
        $(error Please run the ./get-deps script first)
    endif
endif

# Stop on a problem the checks below find, unless only cleaning, which needs
# no toolchain.
ifneq ($(filter-out clean distclean,$(or $(MAKECMDGOALS),default)),)
    override TOOLCHAIN_ERROR = $(error $(1))
else
    override TOOLCHAIN_ERROR =
endif

# Check if CC is Clang.
override CC_IS_CLANG := $(shell ! $(CC) --version 2>/dev/null | grep -q '^Target: '; echo $$?)

# Check if CXX is Clang.
override CXX_IS_CLANG := $(shell ! $(CXX) --version 2>/dev/null | grep -q '^Target: '; echo $$?)

# Check if CFLAGS enables LTO, decided by the last -flto or -fno-lto.
override CFLAGS_HAS_LTO := $(shell ! printf '%s\n' $(CFLAGS) | grep -E '^-f(no-)?lto(=|$$)' | tail -n 1 | grep -q '^-flto'; echo $$?)

# The same for CXXFLAGS.
override CXXFLAGS_HAS_LTO := $(shell ! printf '%s\n' $(CXXFLAGS) | grep -E '^-f(no-)?lto(=|$$)' | tail -n 1 | grep -q '^-flto'; echo $$?)

# Macros to check if a flag is supported, used as $(call MACRO,flag), and
# expanding to 1 or 0. A second argument names another spelling.

# The name of a flag, up to any "=", with the dashes after the first made
# optional, as compilers leave the value out or spell the flag differently.
override FLAG_NAME = -$(subst -,-?,$(patsubst -%,%,$(firstword $(subst =, ,$(1)))))

# Look for a diagnostic naming the flag, in the untranslated C locale. The
# name has to stand on its own, as "-pie" would otherwise be found inside
# a complaint about "-no-pie".
override FLAG_IS_NAMED = grep -qE '(error|warning|note):.*[^[:alnum:]]($(call FLAG_NAME,$(1))$(if $(2),|$(call FLAG_NAME,$(2))))([^-[:alnum:]]|$$)'

# Check if the C compiler supports a flag when compiling.
override CC_HAS_COMPILE_FLAG = $(shell LC_ALL=C $(CC) $(CFLAGS) $(1) -c -x c /dev/null -o /dev/null 2>&1 >/dev/null | $(call FLAG_IS_NAMED,$(1),$(2)); echo $$?)

# The same for the C++ compiler.
override CXX_HAS_COMPILE_FLAG = $(shell LC_ALL=C $(CXX) $(CXXFLAGS) $(1) -c -x c++ /dev/null -o /dev/null 2>&1 >/dev/null | $(call FLAG_IS_NAMED,$(1),$(2)); echo $$?)

# The flag itself when a compiler takes it, and nothing when it does not,
# as the two can be different toolchains.
override CC_FLAG = $(if $(filter 1,$(call CC_HAS_COMPILE_FLAG,$(1),$(2))),$(1))
override CXX_FLAG = $(if $(filter 1,$(call CXX_HAS_COMPILE_FLAG,$(1),$(2))),$(1))

# Check if the C++ compiler, which links, supports a flag when linking,
# linking nothing.
override CXX_HAS_LINK_FLAG = $(shell LC_ALL=C $(CXX) $(CXXFLAGS) $(LDFLAGS) $(1) -Wl,--version 2>&1 >/dev/null | $(call FLAG_IS_NAMED,$(1),$(2)); echo $$?)

# Check if the linker supports a flag by searching its help, as older GNU
# ld take unknown flags for different ones (-no-pie for -n -o -pie).
override LD_HAS_FLAG = $(shell ! LC_ALL=C $(CXX) $(CXXFLAGS) $(LDFLAGS) -Wl,--help 2>/dev/null | grep -qE '(^|[[:space:]])-?$(1)([[:space:],=[]|$$)'; echo $$?)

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

# Make Clang target the freestanding ELF triple of the architecture.
ifeq ($(CC_IS_CLANG),1)
    override CC += \
        -target $(ARCH)-unknown-none-elf
endif
ifeq ($(CXX_IS_CLANG),1)
    override CXX += \
        -target $(ARCH)-unknown-none-elf
    # Use LLD unless LDFLAGS picks another linker.
    override LDFLAGS := \
        -fuse-ld=lld \
        $(LDFLAGS)
endif

# Internal linker flags that should not be changed by the user.
override LDFLAGS += \
    -nostdlib \
    -static \
    -Wl,-z,max-page-size=0x1000 \
    -Wl,-z,noexecstack \
    -Wl,--gc-sections \
    -Wl,-T,linker-scripts/$(ARCH).lds

# Architecture specific internal flags.
ifeq ($(ARCH),x86_64)
    override SHARED_FLAGS += \
        -m64 \
        -march=x86-64 \
        -mno-mmx \
        -mno-sse \
        -mno-red-zone \
        -mcmodel=kernel
    override LDFLAGS += \
        -Wl,-m,elf_x86_64
    override NASMFLAGS := \
        -f elf64 \
        $(NASMFLAGS)
endif
ifeq ($(ARCH),aarch64)
    override SHARED_FLAGS += \
        -mcpu=generic \
        -march=armv8-a+nofp+nosimd \
        -mlittle-endian \
        -mcmodel=small
    override LDFLAGS += \
        -Wl,-m,aarch64elf
endif
ifeq ($(ARCH),riscv64)
    # The ABI comes first, as the instruction set is checked against it.
    override SHARED_FLAGS += \
        -mabi=lp64
    override LDFLAGS += \
        -Wl,-m,elf64lriscv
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
endif

# Add the shared flags to the C and C++ flags, now that they are complete.
override CFLAGS += \
    $(SHARED_FLAGS)
override CXXFLAGS += \
    $(SHARED_FLAGS)

# Check that the compilers work with the given flags, as the checks below
# would otherwise blame a missing feature.
override CC_COMPILE_ERROR := $(shell LC_ALL=C $(CC) $(CFLAGS) -c -x c /dev/null -o /dev/null 2>&1 >/dev/null | grep -i 'error:' | head -n 1)
ifneq ($(CC_COMPILE_ERROR),)
    $(call TOOLCHAIN_ERROR,The C compiler does not work with the given CFLAGS: $(CC_COMPILE_ERROR))
endif
override CXX_COMPILE_ERROR := $(shell LC_ALL=C $(CXX) $(CXXFLAGS) -c -x c++ /dev/null -o /dev/null 2>&1 >/dev/null | grep -i 'error:' | head -n 1)
ifneq ($(CXX_COMPILE_ERROR),)
    $(call TOOLCHAIN_ERROR,The C++ compiler does not work with the given CXXFLAGS: $(CXX_COMPILE_ERROR))
endif

# Check that the compilers emit ELF objects. Go by the macro for ELF targets,
# as GNU as cannot write an object to standard output. Clang is given an ELF
# target, and before version 17 did not define the macro for all of them.
ifneq ($(CC_IS_CLANG),1)
    override CC_EMITS_ELF := $(shell ! $(CC) $(CFLAGS) -dM -E -x c /dev/null 2>/dev/null | grep -q 'define __ELF__ 1'; echo $$?)
    ifneq ($(CC_EMITS_ELF),1)
        $(call TOOLCHAIN_ERROR,The C compiler does not emit ELF objects)
    endif
endif
ifneq ($(CXX_IS_CLANG),1)
    override CXX_EMITS_ELF := $(shell ! $(CXX) $(CXXFLAGS) -dM -E -x c++ /dev/null 2>/dev/null | grep -q 'define __ELF__ 1'; echo $$?)
    ifneq ($(CXX_EMITS_ELF),1)
        $(call TOOLCHAIN_ERROR,The C++ compiler does not emit ELF objects)
    endif
endif

# Some drivers ignore -fuse-ld on some targets, so look for the name of the
# linker asked for in the banner of the one that runs, on each use.
override CXX_FUSE_LD := $(lastword $(filter -fuse-ld=%,$(CXXFLAGS) $(LDFLAGS)))
override CXX_FUSE_LD_NAME := $(firstword $(subst -, ,$(patsubst ld.%,%,$(notdir $(patsubst -fuse-ld=%,%,$(CXX_FUSE_LD))))))
# GNU ld calls itself ld, not bfd.
override CXX_LD_BANNER_NAME := $(patsubst bfd,ld,$(CXX_FUSE_LD_NAME))
override CXX_LD_VERSION = $(shell LC_ALL=C $(CXX) $(CXXFLAGS) $(LDFLAGS) -Wl,--version 2>/dev/null | head -n 1)
override CXX_RUNS_FUSE_LD = $(shell ! printf '%s\n' '$(subst ',,$(CXX_LD_VERSION))' | grep -qiE '(^|[^[:alnum:]])$(CXX_LD_BANNER_NAME)([^[:alnum:]]|$$)'; echo $$?)

ifeq ($(CXX_IS_CLANG),1)
    # Clang hands freestanding links over to another compiler driver on
    # some targets. Look for the linker flags being passed on as they
    # are, which a linker Clang runs itself would be given translated,
    # as the driver it picks need not be named "g++" at all. The check
    # is made again below, so it runs on each use. The print flag is
    # kept in a variable, as older makes take a "#" in a call for a
    # comment.
    override CLANG_PRINT_COMMANDS := -\#\#\#
    override CXX_LINKS_VIA_DRIVER = $(shell ! $(CXX) $(CXXFLAGS) $(LDFLAGS) -Wl,--version $(CLANG_PRINT_COMMANDS) 2>&1 | grep '^ "' | tail -n 1 | grep -q -- '-Wl,'; echo $$?)

    # If it does, or runs another linker, as Clang 10 and older do for
    # RISC-V, link as for the Linux target, where Clang itself runs the
    # linker asked for, and keep that target's configuration files out.
    # The flag is looked for by compiling, as linking is not checked yet.
    ifneq ($(CXX_LINKS_VIA_DRIVER)$(CXX_RUNS_FUSE_LD),01)
        override LDFLAGS += \
            -target $(ARCH)-linux-gnu
        ifeq ($(call CXX_HAS_COMPILE_FLAG,--no-default-config),1)
            override LDFLAGS += \
                --no-default-config
        endif

        # Check that this worked, as the linker flags would otherwise
        # reach a compiler driver that knows nothing of them, or another
        # linker. If no linker runs at all, the check below says why.
        ifeq ($(CXX_LINKS_VIA_DRIVER),1)
            $(call TOOLCHAIN_ERROR,The C++ compiler still hands the link over to another compiler driver)
        endif
        ifneq ($(CXX_LD_VERSION),)
            ifneq ($(CXX_RUNS_FUSE_LD),1)
                $(call TOOLCHAIN_ERROR,The C++ compiler still ignores $(CXX_FUSE_LD) and runs another linker: $(CXX_LD_VERSION))
            endif
        endif
    endif
endif

# The same for linking, once Clang has a linker it can run.
override CXX_LINK_ERROR := $(shell LC_ALL=C $(CXX) $(CXXFLAGS) $(LDFLAGS) -Wl,--version 2>&1 >/dev/null | grep -i 'error:' | head -n 1)
ifneq ($(CXX_LINK_ERROR),)
    $(call TOOLCHAIN_ERROR,The linker does not work with the given LDFLAGS: $(CXX_LINK_ERROR))
endif

# Check that the linker asked for is the one that runs, in any case.
ifneq ($(CXX_FUSE_LD),)
    ifneq ($(CXX_RUNS_FUSE_LD),1)
        $(call TOOLCHAIN_ERROR,The C++ compiler ignores $(CXX_FUSE_LD) and runs another linker: $(CXX_LD_VERSION))
    endif
endif

override CFLAGS += $(call CC_FLAG,-fno-stack-clash-protection)
override CXXFLAGS += $(call CXX_FLAG,-fno-stack-clash-protection)

# Architecture specific checks.
ifeq ($(ARCH),x86_64)
    override CFLAGS += $(call CC_FLAG,-fcf-protection=none)
    override CXXFLAGS += $(call CXX_FLAG,-fcf-protection=none)
    # GCC needs this flag for interrupt handlers and Clang below 3.9 has
    # no name for it, where only a long double could reach the x87.
    override CFLAGS += $(call CC_FLAG,-mno-80387)
    override CXXFLAGS += $(call CXX_FLAG,-mno-80387)
endif
ifeq ($(ARCH),aarch64)
    override CFLAGS += $(call CC_FLAG,-mbranch-protection=none)
    override CXXFLAGS += $(call CXX_FLAG,-mbranch-protection=none)
    # Clang does not take this ABI name.
    ifneq ($(CC_IS_CLANG),1)
        override CFLAGS += $(call CC_FLAG,-mabi=lp64)
    endif
    ifneq ($(CXX_IS_CLANG),1)
        override CXXFLAGS += $(call CXX_FLAG,-mabi=lp64)
    endif
    # Only the linker can work around Cortex-A53 erratum 843419, so
    # require one that can.
    ifeq ($(call LD_HAS_FLAG,--fix-cortex-a53-843419),1)
        override LDFLAGS += \
            -Wl,--fix-cortex-a53-843419
    else
        $(call TOOLCHAIN_ERROR,The linker cannot work around Cortex-A53 erratum 843419)
    endif
endif
ifeq ($(ARCH),riscv64)
    override CFLAGS += $(call CC_FLAG,-fcf-protection=none)
    override CXXFLAGS += $(call CXX_FLAG,-fcf-protection=none)
    # Name Zicsr and Zifencei only if the compilers know them, as older
    # ones have them in the base ISA. The whole compile is checked, as the
    # flag is not always named when an instruction set is rejected.
    override CC_HAS_ZICSR_ZIFENCEI := $(shell ! $(CC) $(CFLAGS) -march=rv64imac_zicsr_zifencei -c -x c /dev/null -o /dev/null 2>/dev/null; echo $$?)
    ifeq ($(CC_HAS_ZICSR_ZIFENCEI),1)
        override CFLAGS += \
            -march=rv64imac_zicsr_zifencei
    else
        override CFLAGS += \
            -march=rv64imac
    endif
    override CXX_HAS_ZICSR_ZIFENCEI := $(shell ! $(CXX) $(CXXFLAGS) -march=rv64imac_zicsr_zifencei -c -x c++ /dev/null -o /dev/null 2>/dev/null; echo $$?)
    ifeq ($(CXX_HAS_ZICSR_ZIFENCEI),1)
        override CXXFLAGS += \
            -march=rv64imac_zicsr_zifencei
    else
        override CXXFLAGS += \
            -march=rv64imac
    endif
    # Clang called this code model "small" before the ISA's own name.
    ifeq ($(call CC_HAS_COMPILE_FLAG,-mcmodel=medlow,-mcode-model),1)
        override CFLAGS += \
            -mcmodel=medlow
    else
        ifeq ($(call CC_HAS_COMPILE_FLAG,-mcmodel=small,-mcode-model),1)
            override CFLAGS += \
                -mcmodel=small
        endif
    endif
    ifeq ($(call CXX_HAS_COMPILE_FLAG,-mcmodel=medlow,-mcode-model),1)
        override CXXFLAGS += \
            -mcmodel=medlow
    else
        ifeq ($(call CXX_HAS_COMPILE_FLAG,-mcmodel=small,-mcode-model),1)
            override CXXFLAGS += \
                -mcmodel=small
        endif
    endif
    # Many cores trap unaligned accesses for the firmware to emulate.
    # Compilers without the flag never make them.
    override CFLAGS += $(call CC_FLAG,-mstrict-align)
    override CXXFLAGS += $(call CXX_FLAG,-mstrict-align)
    # Keep linker relaxation away from gp, which nothing sets up. Linkers
    # without the flag only use gp if the script defines __global_pointer$.
    ifeq ($(call LD_HAS_FLAG,--no-relax-gp),1)
        override LDFLAGS += \
            -Wl,--no-relax-gp
    endif
endif
ifeq ($(ARCH),loongarch64)
    # Clang 16 takes the soft float flags but still records the double
    # float ABI, which no linker mixes with soft float objects, so read
    # the ABI out of the ELF header each compiler writes. LTO is turned
    # off for the check, as it would write bitcode with no such header.
    ifeq ($(CC_IS_CLANG),1)
        override CC_FLOAT_ABI := $(shell $(CC) $(CFLAGS) -fno-lto -c -x c /dev/null -o - 2>/dev/null | od -A n -t x1 -j 48 -N 1)
        ifeq ($(filter %1,$(CC_FLOAT_ABI)),)
            $(call TOOLCHAIN_ERROR,The C compiler does not record the soft float ABI)
        endif
    endif
    ifeq ($(CXX_IS_CLANG),1)
        override CXX_FLOAT_ABI := $(shell $(CXX) $(CXXFLAGS) -fno-lto -c -x c++ /dev/null -o - 2>/dev/null | od -A n -t x1 -j 48 -N 1)
        ifeq ($(filter %1,$(CXX_FLOAT_ABI)),)
            $(call TOOLCHAIN_ERROR,The C++ compiler does not record the soft float ABI)
        endif
    endif
    # Do not go through the GOT for external symbols. Only GCC is checked,
    # as Clang had its flag before the architecture existed.
    ifeq ($(CC_IS_CLANG),1)
        override CFLAGS += \
            -fdirect-access-external-data
    else
        ifeq ($(call CC_HAS_COMPILE_FLAG,-mdirect-extern-access),1)
            override CFLAGS += \
                -mdirect-extern-access
        else
            $(call TOOLCHAIN_ERROR,The C compiler cannot keep external data out of the GOT)
        endif
    endif
    ifeq ($(CXX_IS_CLANG),1)
        override CXXFLAGS += \
            -fdirect-access-external-data
    else
        ifeq ($(call CXX_HAS_COMPILE_FLAG,-mdirect-extern-access),1)
            override CXXFLAGS += \
                -mdirect-extern-access
        else
            $(call TOOLCHAIN_ERROR,The C++ compiler cannot keep external data out of the GOT)
        endif
    endif
    # Clang called this code model "small" before the ISA's own name.
    ifeq ($(call CC_HAS_COMPILE_FLAG,-mcmodel=normal,-mcode-model),1)
        override CFLAGS += \
            -mcmodel=normal
    else
        ifeq ($(call CC_HAS_COMPILE_FLAG,-mcmodel=small,-mcode-model),1)
            override CFLAGS += \
                -mcmodel=small
        endif
    endif
    ifeq ($(call CXX_HAS_COMPILE_FLAG,-mcmodel=normal,-mcode-model),1)
        override CXXFLAGS += \
            -mcmodel=normal
    else
        ifeq ($(call CXX_HAS_COMPILE_FLAG,-mcmodel=small,-mcode-model),1)
            override CXXFLAGS += \
                -mcmodel=small
        endif
    endif
    # Some Clangs do not record the LoongArch ABI in LTO objects, so pass
    # it to LTO if the IR of an empty file does not record it.
    override CC_LTO_HAS_ABI := $(if $(filter 11,$(CC_IS_CLANG)$(CFLAGS_HAS_LTO)),$(shell ! $(CC) $(CFLAGS) -S -emit-llvm -x c /dev/null -o - 2>/dev/null | grep -q target-abi; echo $$?),1)
    override CXX_LTO_HAS_ABI := $(if $(filter 11,$(CXX_IS_CLANG)$(CXXFLAGS_HAS_LTO)),$(shell ! $(CXX) $(CXXFLAGS) -S -emit-llvm -x c++ /dev/null -o - 2>/dev/null | grep -q target-abi; echo $$?),1)

    ifneq ($(CC_LTO_HAS_ABI)$(CXX_LTO_HAS_ABI),11)
        override LDFLAGS += \
            -Wl,-plugin-opt=-target-abi=lp64s
    endif
endif

# Some compilers link static PIEs even when asked for -static, so pass
# them -no-pie when linking if they support it.
ifeq ($(call CXX_HAS_LINK_FLAG,-no-pie),1)
    override LDFLAGS += \
        -no-pie
endif

# Tell the linker as well, as the compiler does not always pass this on.
ifeq ($(call LD_HAS_FLAG,-no-pie),1)
    override LDFLAGS += \
        -Wl,-no-pie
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
# named after them. Each record gets its variable as set here, as target
# specific values, like the -fno-lto below, would otherwise reach it
# through the files depending on it.
override VARSFILES := $(addprefix obj-$(ARCH)/,CC CXX CFLAGS CXXFLAGS CPPFLAGS LDFLAGS)
ifeq ($(ARCH),x86_64)
override VARSFILES += obj-$(ARCH)/NASMFLAGS
endif
$(foreach f,$(VARSFILES),$(eval $(f): override $(notdir $(f)) := $$($(notdir $(f)))))

# Remake the records that differ, compared here rather than by a recipe run
# every time, so that make can still tell when there is nothing to be done.
override CHANGED_VARSFILES := $(foreach f,$(VARSFILES),$(shell printf '%s\n' '$(subst ','\'',$($(notdir $(f))))' | cmp -s - $(f) 2>/dev/null || echo $(f)))
.PHONY: FORCE
FORCE:
$(CHANGED_VARSFILES): FORCE
$(VARSFILES):
	@mkdir -p "$(dir $@)"
	@printf '%s\n' '$(subst ','\'',$($(notdir $@)))' > $@

# Link rules for the final executable.
bin-$(ARCH)/$(OUTPUT): GNUmakefile obj-$(ARCH)/CXX obj-$(ARCH)/CXXFLAGS obj-$(ARCH)/LDFLAGS linker-scripts/$(ARCH).lds $(OBJ)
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
	rm -rf bin-* obj-* .deps-obtained .cache compile_commands.json freestanding-c-hdrs freestanding-cxx-hdrs freestanding-lgrt limine-protocol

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
