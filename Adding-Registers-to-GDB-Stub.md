In this wiki, we introduce a set of (timer) registers along with a new feature description.

# Adding a new feature description
This feature description will contain a subset of registers that the GDB stub will communicate during a debugging session.

1. Create an XML file as in `gdb-xml/arc-aux-other.xml` with the following template:
    ```
    <?xml version="1.0"?>

    <!DOCTYPE feature SYSTEM "gdb-target.dtd">
    <feature name="org.gnu.gdb.arc.aux-other">

      <!-- to be filled in in next section -->

    </feature>
    ```
    You may study [ GDB's online doc about target description](https://sourceware.org/gdb/onlinedocs/gdb/Target-Description-Format.html#Target-Description-Format) to get familiar with it.

1. Add definitions of registers and the registers themselves:
    ```
      <flags id="timer_ctrl_type" size="4">
        <field name="IE" start="0" end="0"/>
        <field name="NH" start="1" end="1"/>
        <field name="W"  start="2" end="2"/>
        <field name="IP" start="3" end="3"/>
        <field name="PD" start="4" end="4"/>
      </flags>
      <!-- timer registers -->
      <reg name="timer_count0" bitsize="32" regnum="44"                        group="general"/>
      <reg name="timer_ctrl0"  bitsize="32" regnum="45" type="timer_ctrl_type" group="general"/>
      <reg name="timer_limit0" bitsize="32" regnum="46"                        group="general"/>
    ```
    __Note 1:__ It is of paramount importance that the `regnum` here must sequentially follow the largest `regnum` in other `arc...xml` feature descriptions.   
    __Note 2:__ If you replace `group="general"` with `group=""`, then the register will NOT be displayed with `info registers`. To examine its value you have to ask it explicitly by `print $reg_name`.    
    __Note 3:__ If you don't determine the type, it will be `uint32`.

1. Validate the changes:  
    ```
    xmllint --dtdvalid /path/to/gdb/gdb/features/gdb-target.dtd --noout /path/to/qemu/gdb-xml/arc-aux-other.xml
    ```

1. Add the XML file to `/path/to/qemu/configure` to be processed:
    ````
      arc)
        gdb_xml_files="... arc-aux-other.xml ..."
      ;;
    ````


# Add the registers enum to GDB stub
In `/path/to/qemu/target/arc/cpu.h` add those registers to GDB stub so it can be interpreted by [getter/setter](#implementing-the-gettersetter):
```
enum gdb_aux_other_regs {
  /* timers */
  GDB_AUX_OTHER_REG_TIMER_CNT0 = 0,   /* timer 0 counter */
  GDB_AUX_OTHER_REG_TIMER_CTRL0,      /* timer 0 control */
  GDB_AUX_OTHER_REG_TIMER_LIM0,       /* timer 0 limit   */
  GDB_AUX_OTHER_REG_LAST
};
```
__Note:__ The enums here must be in the same order that they appear in the feature description. This also means that each feature description must have its own type of `enum` defined.

# Subscribe the getter/setter for new registers
If you are extending an existing feature description, skip to the [next step](#implementing-the-gettersetter). In `/path/to/qemu/target/arc/gdbstub.c`, register the new `coprocessor` by adding the lines below to `arc_cpu_register_gdb_regs_for_features()` function:
```
void arc_cpu_register_gdb_regs_for_features(ARCCPU *cpu)
{
    CPUState *cs = CPU(cpu);
    ...
    gdb_register_coprocessor(cs,
                             arc_aux_other_gdb_get_reg,    /* getter */
                             arc_aux_other_gdb_set_reg,    /* setter */
                             GDB_AUX_OTHER_REG_LAST,       /* number of registers */
                             "arc-aux-other.xml",          /* feature file */
                             0);                           /* position in g packet */
    ...
}

```
`arc_aux_other_gdb_get_reg` and `arc_aux_other_gdb_set_reg` are functions that their implementations follow in next section.

# Implementing the getter/setter
The getter/setter are static functions defined in `/path/to/qemu/target/arc/gdbstub.c`:
```
static int
arc_aux_other_gdb_get_reg(CPUARCState *env, uint8_t *mem_buf, int regnum)
{
  uint32_t regval = 0;
  switch (regnum)
  {
    case GDB_AUX_OTHER_REG_TIMER_CNT0:
      regval = env->timer[0].T_Count;
      break;
    case GDB_AUX_OTHER_REG_TIMER_CTRL0:
      regval = env->timer[0].T_Cntrl;
      break;
    case GDB_AUX_OTHER_REG_TIMER_LIM0:
      regval = env->timer[0].T_Limit;
      break;
    default:
      assert(!"Unsupported other auxiliary register is being read.");
  }
  return gdb_get_reg32(mem_buf, regval);
}


static int
arc_aux_other_gdb_set_reg(CPUARCState *env, uint8_t *mem_buf, int regnum)
{
  uint16_t regval = ldl_p(mem_buf);
  switch (regnum)
  {
    case GDB_AUX_OTHER_REG_TIMER_CNT0:
      env->timer[0].T_Count = regval;
      break;
    case GDB_AUX_OTHER_REG_TIMER_CTRL0:
      env->timer[0].T_Cntrl = regval;
      break;
    case GDB_AUX_OTHER_REG_TIMER_LIM0:
      env->timer[0].T_Limit = regval;
      break;
    default:
      assert(!"Unsupported other auxiliary register is being written.");
  }
  return 4;
}
```
__Note:__ Keep in mind that the not all registers are meant to be altered. In that case, just have `case` that does nothing.


#### Happy debugging /:)