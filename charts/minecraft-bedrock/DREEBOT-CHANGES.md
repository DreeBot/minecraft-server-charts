# DreeBot thin fork of itzg/minecraft-server-charts `minecraft-bedrock` 2.9.0

Single change: `minecraftServer.nethernetTcp` (default true) adds a TCP container
port and a TCP Service port on the same number / NodePort as UDP.

Bedrock 1.26 only supports the NetherNet transport, whose handshake is HTTP over
TCP on server-port. Everything else is configured from outside the chart:
- server listens on the NodePort number: `minecraftServer.serverPort=<nodePort>`
- advertised UDP address: `extraEnv.HOST_IP` (downward API `status.hostIP`) and
  `extraEnv.SERVER_UDP_PORTS=$(HOST_IP):<port>:<port>`
