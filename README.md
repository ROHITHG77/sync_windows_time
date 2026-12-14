# Windows Time Sync Tool ⏰

Update Windows clock by syncing with NTP servers - the built-in sync simply doesn't work on my computer.

## Why

Built after frustration with Windows' sync repeatedly failing. This tool actually works.

## Features

- Pure PowerShell - nothing to install
- Uses multiple NTP servers (Google, Windows, NIST) with automatic fallback
- Shows time difference
- Auto-updates system time
- Requests administrator privileges on its own (UAC prompt)

## Requirements

- Windows OS
- Windows PowerShell 5.1 (built into Windows 10/11) or PowerShell 7+
- Administrator privileges (for setting the system time)

## Files

| File | Purpose |
| --- | --- |
| `sync.ps1` | The sync script |
| `run_sync.bat` | Double-click launcher - runs `sync.ps1` without changing PowerShell's execution policy |

## Usage

### One-time Sync

1. Double-click `run_sync.bat`
2. Click **Yes** on the UAC prompt
3. The script will automatically:
   - Connect to available NTP servers
   - Display the time difference
   - Update your system time

That's it! Your system clock is now accurate.

You can also run it from a PowerShell window:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\sync.ps1
```

### Auto-run at Windows Startup

To automatically sync your clock every time Windows starts:

1. Press `Win + R` to open the Run dialog
2. Type `shell:startup` and press Enter
3. Create a shortcut to `run_sync.bat` in this folder
   - Right-click in the Startup folder → New → Shortcut
   - Browse to the location of `run_sync.bat` and select it
   - Click Next and Finish

You will get a UAC prompt at each login.

Alternatively, set up a scheduled task (no UAC prompt):

1. Open Task Scheduler (search for it in the Start menu)
2. Create a Basic Task
   - Set trigger to "When I log on"
   - Action: Start a program
   - Program/script: Select the full path to `run_sync.bat`
3. Open the task's Properties and tick "Run with highest privileges"

## How It Works

The script sends an NTP request over UDP (port 123) using .NET sockets, reads the transmit timestamp from the reply, converts it to local time, and sets the system clock with the built-in `Set-Date` cmdlet. Changing the system time is a protected operation, so the script relaunches itself as administrator if needed.

## License

Feel free to use, modify, and distribute this code however you like!

## Contributions

Found a bug or want to improve something? Pull requests are welcome!
