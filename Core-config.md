Core config is a XML file containing information shared between all channels to a channel, which is which channels to join and commands of which users to ignore. It is stored in:
* ```<Work Folder>/Bot/Config.xml```

# Example content
```xml
<?xml version="1.0" encoding="utf-8"?>
<CoreConfig xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <ChannelsToJoin>
    <Channel>suicidemachine</Channel>
  </ChannelsToJoin>
  <IgnoredUsers />
</CoreConfig>
```