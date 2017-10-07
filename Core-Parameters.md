Configuring the mor1kx core can be a daunting task.  The below is an attempt to explain how each parameter can be configure, what the configuration a does and why you might want to use it.

|Parameter|Description|Default|Values|Usage?|
|---------|-----------|-------|------|------|
|FEATURE_DEBUGUNIT|Enables hardware breakpoints and advanced debug unit interface|`NONE`|`ENABLED` `NONE`|OpenOCD|
|FEATURE_CMOV|Enables the `l.cmov` instruction|`ENABLED`|`ENABLED` `NONE`| |
|FEATURE_ADDC|Enables the 'l.addc` instruction|`ENABLED`|`ENABLED` `NONE`| |
|FEATURE_SRA|Enables the 'l.dra` instruction|`ENABLED`|`ENABLED` `NONE`| |
|FEATURE_ROR|Enables the 'l.ror` instruction|`NONE`|`ENABLED` `NONE`| |
|FEATURE_EXT|Enables the 'l.ext` instruction|`NONE`|`ENABLED` `NONE`| |
|FEATURE_FFL1|Enables the 'l.ffl1` instruction|`ENABLED`|`ENABLED` `NONE`|Linux|
|FEATURE_ATOMIC|Enables the 'l.lwa` and `l.swa` instructions|`ENABLED`|`ENABLED` `NONE`|Linux SMP|

<pre>
        /* hardware breakpoints and debug unit interface for OpenOCD, REQUIRED.  */
        .FEATURE_DEBUGUNIT              ("ENABLED"),

        /* Support for the CMOV instruction, not needed, not used in kernel.  */
        .FEATURE_CMOV                   ("ENABLED"),

        /* Enables cache line snoop and coreid registers, RECOMMENDED.  */
        .FEATURE_MULTICORE              ("ENABLED"),

        /* Enables "traceport" debugging for Verilator we use DEBUG UNIT, not needed.  */
        .FEATURE_TRACEPORT_EXEC         ("ENABLED"),

        /* ICACHE Nice to have, but not required.  */
        .FEATURE_INSTRUCTIONCACHE       ("ENABLED"),
        /* Default cache changes, not sure of background but I recommend
           going with these.  */
        .OPTION_ICACHE_BLOCK_WIDTH      (5),
        .OPTION_ICACHE_SET_WIDTH        (7),
        .OPTION_ICACHE_WAYS             (1),
        .OPTION_ICACHE_LIMIT_WIDTH      (32),

        /* MMUs are REQUIRED. */
        .FEATURE_IMMU                   ("ENABLED"),
        .FEATURE_DMMU                   ("ENABLED"),

        /* DACACHE is Nice to have, but not required.  I saw some bugs in
           this when testing multicore so I disabled it actually!  */
        .FEATURE_DATACACHE              ("ENABLED"),
        /* Again not sure why these are different then defaults.  But I
           recommend going with these sizes.  */
        .OPTION_DCACHE_BLOCK_WIDTH      (5),
        .OPTION_DCACHE_SET_WIDTH        (7),
        .OPTION_DCACHE_WAYS             (1),
        .OPTION_DCACHE_LIMIT_WIDTH      (31),

        /* Control the bus interface,  most openrisc stuff usese wishbone
           but you can use what you like.  */
        .IBUS_WB_TYPE                   ("B3_REGISTERED_FEEDBACK"),
        .DBUS_WB_TYPE                   ("B3_REGISTERED_FEEDBACK"),
        /* The core implementation Cappuccino supports MMU etc, use this
           one. REQUIRED.  */
        .OPTION_CPU0                    ("CAPPUCCINO"),
        /* For the kernel this is needed, but I know you have patches to
           fix this.  */
        .OPTION_RESET_PC                (32'h00000100)
</pre>

All parameters
<pre>
    parameter OPTION_OPERAND_WIDTH	= 32,
    parameter OPTION_CPU0		= "CAPPUCCINO",

    parameter FEATURE_DATACACHE		= "NONE",
    parameter OPTION_DCACHE_BLOCK_WIDTH	= 5,
    parameter OPTION_DCACHE_SET_WIDTH	= 9,
    parameter OPTION_DCACHE_WAYS	= 2,
    parameter OPTION_DCACHE_LIMIT_WIDTH	= 32,
    parameter OPTION_DCACHE_SNOOP = "NONE",

    parameter FEATURE_DMMU		= "NONE",
    parameter FEATURE_DMMU_HW_TLB_RELOAD = "NONE",
    parameter OPTION_DMMU_SET_WIDTH	= 6,
    parameter OPTION_DMMU_WAYS		= 1,

    parameter FEATURE_INSTRUCTIONCACHE	= "NONE",
    parameter OPTION_ICACHE_BLOCK_WIDTH	= 5,
    parameter OPTION_ICACHE_SET_WIDTH	= 9,
    parameter OPTION_ICACHE_WAYS	= 2,
    parameter OPTION_ICACHE_LIMIT_WIDTH	= 32,

    parameter FEATURE_IMMU		= "NONE",
    parameter FEATURE_IMMU_HW_TLB_RELOAD = "NONE",
    parameter OPTION_IMMU_SET_WIDTH	= 6,
    parameter OPTION_IMMU_WAYS		= 1,

    parameter FEATURE_TIMER		= "ENABLED",
    parameter FEATURE_DEBUGUNIT		= "NONE",
    parameter FEATURE_PERFCOUNTERS	= "NONE",
    parameter OPTION_PERFCOUNTERS_NUM = 0,



    parameter FEATURE_PIC		= "ENABLED",  Enable the internal PIC
    parameter OPTION_PIC_TRIGGER	= "LEVEL",    "LEVEL" "EDGE" "LATCHED_LEVEL"
    parameter OPTION_PIC_NMI_WIDTH	= 0,          Non maskable interrupts width, 0-32, starting at 0

    parameter FEATURE_DSX		= "ENABLED",  Enable setting this SR[DSX] flag when raising exceptions in a delay slot
    parameter FEATURE_RANGE		= "ENABLED",  Enable checking and raising range exceptions
    parameter FEATURE_OVERFLOW		= "ENABLED",
    parameter FEATURE_CARRY_FLAG	= "ENABLED",

    parameter FEATURE_FASTCONTEXTS	= "NONE",

    parameter OPTION_RF_CLEAR_ON_INIT	= 0,          Refister File
    parameter OPTION_RF_NUM_SHADOW_GPR	= 0,
    parameter OPTION_RF_ADDR_WIDTH	= 5,
    parameter OPTION_RF_WORDS		= 32,
    parameter OPTION_RESET_PC		= {{(OPTION_OPERAND_WIDTH-13){1'b0}},
					   `OR1K_RESET_VECTOR,8'd0},
    parameter FEATURE_MULTIPLIER	= "THREESTAGE",  "PIPELINED"  "SERIAL" "SIMULATION" "NONE"
    parameter FEATURE_DIVIDER		= "SERIAL",      "SIMULATION" "NONE"

    parameter FEATURE_MAC		= "NONE",     Multiply and accumulate instructions
    parameter FEATURE_SYSCALL		= "ENABLED",
    parameter FEATURE_TRAP		= "ENABLED",
    parameter FEATURE_ADDC		= "ENABLED",
    parameter FEATURE_SRA		= "ENABLED",
    parameter FEATURE_ROR		= "NONE",
    parameter FEATURE_EXT		= "NONE",
    parameter FEATURE_CMOV		= "ENABLED",
    parameter FEATURE_FFL1		= "ENABLED",
    parameter FEATURE_ATOMIC		= "ENABLED",
    parameter FEATURE_CUST1		= "NONE",
    parameter FEATURE_CUST2		= "NONE",
    parameter FEATURE_CUST3		= "NONE",
    parameter FEATURE_CUST4		= "NONE",
    parameter FEATURE_CUST5		= "NONE",
    parameter FEATURE_CUST6		= "NONE",
    parameter FEATURE_CUST7		= "NONE",
    parameter FEATURE_CUST8		= "NONE",
    parameter FEATURE_FPU		= "NONE", // ENABLED|NONE: actual for cappuccino pipeline only
    parameter OPTION_SHIFTER		= "BARREL",  "SERIAL"
    parameter FEATURE_STORE_BUFFER	= "ENABLED",  Load store unit stor buffer
    parameter OPTION_STORE_BUFFER_DEPTH_WIDTH = 8,
    parameter FEATURE_MULTICORE	= "NONE",    coreid and numcore SPRs
    parameter FEATURE_TRACEPORT_EXEC = "NONE",     verilator
    parameter BUS_IF_TYPE		= "WISHBONE32",    - must be so
    parameter IBUS_WB_TYPE		= "B3_READ_BURSTING",  "B3_REGISTERED_FEEDBACK" "CLASSIC" 
    parameter DBUS_WB_TYPE		= "CLASSIC"
</pre>