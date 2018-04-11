As seen in the last part of my video, a little bug might stop you from hearing sounds or even use the program. The fix is pretty easy:

```
sudo nano /usr/bin/seeed-voicecard
```

Comment out the following line, by starting them with a "#"

```
cp /etc/voicecard/asound_2mic.conf /etc/asound.conf

echo "get old hw number"
old=$(cat /etc/asound.conf | grep hw: | awk 'NR==1 {print $2}' | sed 's/\"//g')

echo "replace new hw:${hw},0"
sed -i -e "s/${old}/hw:${hw},0/g" /etc/asound.conf

cp /etc/voicecard/wm8960_asound.state /var/lib/alsa/asound.state
```