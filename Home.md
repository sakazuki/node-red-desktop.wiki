# Environment Variables

|Name|Description|
|----|----|
|LISTEN_IP=127.0.0.1|Node-RED server's listen IP|
|LISTEN_PORT=1880|Node-RED server's listen Port|
|NODE_DEBUG=Node-RED-Desktop-debug|show DevTools menu|
|UPDATE_CHANNEL=dev|set update channel. (not supported yet)|

# Resources

### Related Directory
- Windows
  - `%USERPROFILE%\.Node-RED-Desktop\`
  - `%USERPROFILE%\AppData\Local\Programs\Node-RED-Desktop\`
  - `%USERPROFILE%\AppData¥Roaming\Node-RED-Desktop\`

- Mac
  - `${HOME}/.Node-RED-Desktop/`
  - `${HOME}/Library/Application Support/Node-RED-Desktop/`
  - `${HOME}/Library/Logs/Node-RED-Desktop/`


# Procedure to setup the resource of this application.

### How to create icon files

1. Download a SVG file from [Node-RED resource page](https://nodered.org/about/resources/)
1. Export a PNG file (1024x1024) with [Boxy SVG](https://boxy-svg.com/) or others.
1. Use [electron-icon-generator](https://www.npmjs.com/package/electron-icon-generator) to create icon files




