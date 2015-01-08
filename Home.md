Welcome to the sooty wiki!

Sooty is a basic korn shell script written to provide ease-of-use ‘menu’ driven execution of common pentesting tools. It is written and tested on Kali Linux but should run on all *nix OS’s providing the Kornshell scripting module is installed.

Currently it will automate the execution of hydra to crack the most popular webmail acounts (Hotmail, Gmail, AOL etc) and facebook.py to crack facebook accounts. It also provides the option to auto build a password dictionary on the fly if required using ‘sweep’.

These apps must be installed on your system for this to work. With the exception of ‘sweep’, these programs are written by programmers far cleverer than me and I can offer no support on these applications. Use of the applications is subject to their terms and conditions.

Change the following line to point to the directory where you have facebook.py installed on your machine:
FACEBOOK_PY_DIR=/root/sootyandsweep

To run the script type ./sooty from within the directory you have installed the script.

Further pentesting apps to be added in future releases.
