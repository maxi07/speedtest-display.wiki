To make the script run at startup, follow these steps.
1. Create a folder startup at ~ or run ```mkdir ~/startup```
2. Create a file with ```nano startup.sh```
3. Copy the following content

```bash

#!/bin/bash

# Start speedtest-display
cd ~/speedtest-display/
python3 run-speedtest-display.py
exit
```

4. Make the script executable with ```chmod +x ./startup.sh```