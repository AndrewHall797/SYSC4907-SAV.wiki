# Running AirSim in WSL (general):
https://microsoft.github.io/AirSim/airsim_ros_pkgs/#how-to-run-airsim-on-windows-and-ros-wrapper-on-wsl

## Connecting to AirSim:
- `export WSL_HOST_IP=$(cat /etc/resolv.conf | grep nameserver | awk '{print $2}')`
- `roslaunch <pkg name> <.launch file name> output:=screen host:=$WSL_HOST_IP`

## Running GUI programs:
- `export DISPLAY=$(cat /etc/resolv.conf | grep nameserver | awk '{print $2}'):0`

# Common issues:

## Line-ending characters are wrong
- Error might look like:
  - `/usr/bin/env: ‘python3\r’: Permission denied`
- Change them to Linux line-ending chars (LF)

## Scripts don't have execute permission:
- ERROR: cannot launch node of type [sensors/lidar.py]: Cannot locate node of type [lidar.py] in package [sensors]. Make sure file exists in package path and permission is set to executable (chmod +x)
- https://askubuntu.com/questions/889344/command-to-perform-a-recursive-chmod-to-make-all-sh-files-within-a-directory-ex
  - `find /directory/of/interest/ -type f -iname "*.py" -exec chmod +x {} \;`