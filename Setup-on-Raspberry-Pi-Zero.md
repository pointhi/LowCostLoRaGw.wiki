### Build Project for Raspberry Pi Zero with Gateway V1.0

1. Update Reset Pin ```SX1272.h```
   ```c
   #define SX1272_RST  3 // Writing PI Pin 4, BCM Pin 23
   ```
2. Build project for Raspberry Pi Zero (originally build for other raspberry pi revision)
   ```bash
   make lora_gateway
   ```

### Add Cloud integrations

*// TODO*

### Fix standard login

*// TODO*