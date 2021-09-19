Overall, it actually worked well
--------------------------------
Especially considering that we had left the motor in a setup meant for the at-home challenges, with camera in different mode etc.
All that was comparably easy to revert for a match setup.

[[images/fair.jpg]]


Crew Size
---------
.. was absolute minimum of two.
Operating the robot requires one person on joystick and one on button board.


New Dual-Motor Ball Ejector
---------------------------
.. had never been fully setup. It "worked", but the two motors need more electrical power than the original single motor setup.
Tried to work around that with a "low power" mode that conserves power via slower intake conveyors etc.


Intake relied on manual setup
-----------------------------
Had to be 'up' to calibrate initial angle because absolute encoded never worked.
Easy to forget, which can result in burned out motors.

Added limit switch to 'home' on startup.


Autonomous Moves file parser
----------------------------
If there's one or more errors in the file, the whole file is being ignored.

Could try to ignore the broken auto-sequence, then continue on the next one, but that's a hard problem. Once there's an error, how is software to guess from where on the file is again "correct"?

Could only ignore moves from the error on but take what we parsed so far, but then again a cursory glance at the display might suggest: "There are some auto sequences, looks like we're OK". Only when you looks closer you'd see that some are missing... So the safer way is that you get all or nothing. The file must be error-free.



