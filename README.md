# pytes_rs232
Short util for linux. To send a battery status request to the Pytes/Voltacon Ebox 48100 server rack battery and write the response to a file.

Not written by AI !

Build with GCC

Call with:
./read_batts [com device path]

Will write a file (ttyDump.dat) to the current directory.
Example:

PYTES>pwr
@
Power Volt   Curr   Tempr  Tlow   Thigh  Vlow   Vhigh  Base.St  Volt.St  Curr.St  Temp.St  Coulomb  Time                 B.V.St   B.T.St
1     54121  15042  19000  18000  18000  3379   3385   Charge   Normal   Normal   Normal   74%      2026-12-27 01:47:13  Normal   Normal
2     54141  15467  18000  18000  18000  3382   3388   Charge   Normal   Normal   Normal   74%      2026-12-27 01:47:12  Normal   Normal
3     -      -      -      -      -      -      -      Absent   -        -        -        -        -                    -        -
4     -      -      -      -      -      -      -      Absent   -        -        -        -        -                    -        -
5     -      -      -      -      -      -      -      Absent   -        -        -        -        -                    -        -
6     -      -      -      -      -      -      -      Absent   -        -        -        -        -                    -        -
7     -      -      -      -      -      -      -      Absent   -        -        -        -        -                    -        -
8     -      -      -      -      -      -      -      Absent   -        -        -        -        -                    -        -
Command completed successfully
$$


