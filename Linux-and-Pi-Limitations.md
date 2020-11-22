SuiBot-V2 works fine using Mono on Raspberry Pi Zero (and probably more powerful ones as well). However, the UI obviously doesn't work. There are also some limitations at least when it comes to a very limited Pi Zero when it comes to performance and as such, I personally recommend restarting Pi once a day to make sure performs relatively well.

Thus, here are some recommendations on configuring it on Pi Zero:

# Root
Content of ``/home/pi/Scripts/Shutdowntasks.sh``:
```bash
while pgrep mono
do
killall -2 mono
sleep 10;
done

/sbin/shutdown -r now
```

This should allow the bot to perform required shutdown tasks (like storing user databases from ram to XML etc.).
Make sure to set an executable flag with ``chmod 700``.

Content of crontab file (``sudo crontab -e``):
```
0 5 * * * /home/pi/Scripts/Shutdowntasks.sh
```

This restarts the bot at 5:00am

# Bot (user)
Content of ``/home/bot/startup.sh``:
```bash
#!/bin/bash

echo Running SuiBotV2
screen -d -m -S Bot
sleep 2
screen -S Bot -p 0 -X exec bash /home/bot/twitchbot.sh
sleep 3
```

Content of ``/home/bot/twitchbot.sh``:
```bash
cd /home/bots/SuiBot-V2/
echo Running SuiBotV2
mono SuiBot-V2.exe
```

Content of crontab file (``crontab -e``):
```
@reboot sh /home/bot/startup.sh
```