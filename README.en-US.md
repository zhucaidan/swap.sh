

# swap.sh
Linux VPS One-Click Add/Remove Swap Virtual Memory

Description: Many VPS servers have insufficient memory, causing numerous processes to be terminated. When this occurs, adding Swap virtual memory is necessary. This one-click script is provided for convenience, especially for beginners or those who prefer an effortless setup.

Script:
Note: The script does not support OpenVZ architecture. It will exit automatically if OpenVZ is detected during installation.

Run command:

```
wget https://raw.githubusercontent.com/zhucaidan/swap.sh/main/swap.sh && bash swap.sh
```

Then follow the on-screen prompts to proceed. Remember to enter only numeric values when adding swap; the default unit is M.
