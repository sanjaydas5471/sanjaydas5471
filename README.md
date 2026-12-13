# Termux Python setup

Run these commands in the Termux app on Android to update packages and install Python, Termux:API, and the `requests` library:

```sh
pkg update -y && pkg upgrade -y
pkg install python termux-api -y
pip install requests
```
