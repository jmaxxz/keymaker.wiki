##How to use this project with a CHIP computer

[Flash your chip with the latest OS.](http://flash.getchip.com/) I recommend a headless version be used as it **should** boot faster.

[Connect to the chip via UART.](http://docs.getchip.com/chip.html#headless-chip)

Configure a network connection.
```bash
sudo nmcli device wifi connect '(your wifi network name/SSID)' password '(your wifi password)' ifname wlan0
```

###Install prereqs

```bash
sudo apt-get install git

# Install NodeJS 6.x
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs

# Noble JS prereqs
sudo apt-get install -y bluetooth bluez libbluetooth-dev libudev-dev
```

###Install this project

```bash
git clone https://github.com/jmaxxz/keymaker.git
cd keymaker/node_tools
npm install
npm run build
```

### Configure environment
```bash
# Configure the default environment settings file
cp environment.json.dist environment.json
# Get jwt token
node dst/init_env.js
```
![get jwt token](https://i.imgur.com/LZz10WX.png)

Use a text editor like nano to replace `<token>` in your environment.json file with jwt toke returned by init_env.js.

### Extra firmware key

The following will only work if you are near a lock you own or have guest access on.

```bash
sudo node dst/get_keys_from_lock.js
```



