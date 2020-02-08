Connection config is a XML file containing information related to connecting to Twitch. It is stored in:
* ```<Work Folder>/Bot/ConnectionConfig.suixml```

It can be edited using SuiBot-V2-Windows UI by going to:
* ```File -> Connection Settings```

# Example content
```xml
<?xml version="1.0" encoding="utf-8"?>
<ConnectionConfig xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <Server>irc.chat.twitch.tv</Server>
  <Port>6667</Port>
  <Username>suicidemachinebot</Username>
  <Password>authy_here</Password>
</ConnectionConfig>
```