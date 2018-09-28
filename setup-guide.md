**This guide is written for ubuntu, but is general enough that it should work for most linux distros.**

If you are on a windows 10 system, I recommend using windows linux subsystem.

1. Ensure you have python3 and mysql-server installed (sudo apt-get install python3 mysql-server)
2. **If Needed:** Install non-python project dependencies (sudo apt-get install gcc python3-dev). These are used when installing the necessary python modules.
3. Create mysql database (by default we call it 'mongchatdev' with user 'mongchatdev' and passsword 'password')
4. Create virtual python envrionment (python3 -m venv env)
5. Activate virtual environment (source env/bin/activate)
6. Run setup script (python3 setup.py install)
7. Run mchat (./bin/mchat_run). **Note:** you made need to give yourself execute permissions to do this. ('man chmod' for more info)
