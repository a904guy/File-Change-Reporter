# Change Reporter

A powerful Python application that monitors file system changes and Git repository modifications, reporting them to Slack only when changes are detected. It combines Git-based change detection with filesystem-level monitoring using content hashing and metadata tracking.

## Features

- **Git Change Detection**: Monitor Git repositories with configurable reference points (commits, branches, tags)
- **Filesystem Drift Monitoring**: Track file changes using Blake2 content hashing and metadata
- **Smart Exclude Patterns**: Support for wildcard patterns and custom ignore files
- **Slack Integration**: Organized thread-based notifications with optional file uploads
- **Persistent Indexing**: Maintains filesystem state between runs using `.fs_index.json`
- **Silent Operation**: Only reports when changes are actually detected
- **Flexible File Uploads**: Upload changed files to Slack with size limits and filtering

## Installation

1. **Clone or download** the `change_reporter` script
2. **Install dependencies**:
   ```bash
   pip install requests
   ```
3. **Make executable**:
   ```bash
   chmod +x change_reporter
   ```

## Configuration

### Environment Variables

Set these environment variables or pass them as command-line arguments:

```bash
export SLACK_BOT_TOKEN="xoxb-your-bot-token-here"
export SLACK_CHANNEL="C1234567890"  # Channel ID or #channel-name
export MAX_FILE_MB="40"              # Optional: max file upload size
```

### Slack Bot Setup

1. Create a Slack app at https://api.slack.com/apps
2. Add the following bot token scopes:
   - `chat:write`
   - `files:write`
   - `channels:read`
   - `groups:read`
3. Install the app to your workspace
4. Copy the Bot User OAuth Token (starts with `xoxb-`)

### Ignore Patterns

Create `~/.changeignore` to define global exclude patterns:

```
# Comments start with #
*.tmp
*.log
node_modules
.DS_Store
__pycache__
*.pyc
logs/*
temp/**
```

## Usage

### Basic Usage

Monitor current directory for Git changes:
```bash
./change_reporter --directory . --token xoxb-... --channel C1234567890
```

### Git Change Detection

Compare against a specific branch:
```bash
./change_reporter --directory /path/to/repo --since origin/main
```

Compare against a specific commit:
```bash
./change_reporter --directory . --since HEAD~5
```

Include untracked files (default behavior):
```bash
./change_reporter --directory . --since main
```

Exclude untracked files:
```bash
./change_reporter --directory . --since main --no-untracked
```

### File Uploads

Upload Git-detected changed files:
```bash
./change_reporter --directory . --git-upload --max 10
```

Upload filesystem drift files:
```bash
./change_reporter --directory /data --fs-upload
```

### Custom Excludes

Add custom exclude patterns:
```bash
./change_reporter --directory . --exclude "*.tmp" --exclude "logs/*" --exclude "build/**"
```

Include only specific patterns (filesystem monitoring):
```bash
./change_reporter --directory . --include-glob "*.py" --include-glob "*.js"
```

### Advanced Options

Full-featured monitoring with uploads:
```bash
./change_reporter \
  --directory /path/to/project \
  --since origin/main \
  --git-upload \
  --fs-upload \
  --max 20 \
  --batch-delay 2.0 \
  --exclude "node_modules" \
  --exclude "*.log"
```

## Command Line Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `--directory` | `.` | Path to directory root or subdirectory |
| `--since` | `None` | Git ref to diff against (e.g., `origin/main`, `HEAD~1`) |
| `--no-untracked` | `False` | Exclude untracked files from git check |
| `--no-summary` | `False` | Do not post git diff summary |
| `--batch-delay` | `1.2` | Delay between Slack uploads (seconds) |
| `--max` | `0` | Max number of files to upload (0 = unlimited) |
| `--token` | `$SLACK_BOT_TOKEN` | Slack bot token |
| `--channel` | `$SLACK_CHANNEL` | Slack channel ID or name |
| `--index-file` | `<dir>/.fs_index.json` | Filesystem index file path |
| `--exclude` | `[]` | Exclude pattern (can specify multiple) |
| `--include-glob` | `[]` | Include only these patterns (filesystem mode) |
| `--fs-upload` | `False` | Upload files detected by filesystem drift |
| `--git-upload` | `False` | Upload files detected by git logic |

## How It Works

### Git Layer
- Uses `git diff` to detect changes against specified references
- Tracks both staged and unstaged modifications
- Optionally includes untracked files
- Generates diff summaries with configurable context

### Filesystem Layer
- Creates a `.fs_index.json` file tracking file metadata and Blake2 hashes
- Detects added, removed, modified, and renamed files
- Compares current state against previous index
- Handles file renames by matching content hashes

### Slack Integration
- Creates threaded conversations for organized reporting
- Supports file uploads with automatic type detection
- Respects file size limits and provides skip notifications
- Includes file metadata (size, modification time, hash) in skip messages

## Output Examples

### Git Changes Detected
```
📣 Change report for `my-project` [git]
📦 Repo `my-project`: git detected 3 changed file(s) vs `origin/main`
• `src/main.py` size 1024 mtime 2025-09-25 10:30:15
• `README.md` size 2048 mtime 2025-09-25 10:32:22
• `config.json` size 512 mtime 2025-09-25 10:28:45
```

### Filesystem Drift
```
🧭 Filesystem drift in `my-project` detected.
➕ `new_file.txt` size 256 mtime 2025-09-25 11:00:00
✏️ `existing.py` size 800 → 900 hash abc123 → def456 mtime 2025-09-25 10:45:30
🔁 `old_name.js` → `new_name.js` mtime 2025-09-25 09:15:00 → 2025-09-25 11:05:00
```

## Automation

### Cron Jobs
Run every 15 minutes:
```bash
*/15 * * * * /path/to/change_reporter --directory /important/project >/dev/null 2>&1
```

### Systemd Timer
Create `/etc/systemd/system/change-reporter.service`:
```ini
[Unit]
Description=Change Reporter
After=network.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/change_reporter --directory /srv/data
Environment=SLACK_BOT_TOKEN=xoxb-your-token
Environment=SLACK_CHANNEL=C1234567890
User=monitor
```

Create `/etc/systemd/system/change-reporter.timer`:
```ini
[Unit]
Description=Run Change Reporter every 10 minutes

[Timer]
OnCalendar=*:0/10
Persistent=true

[Install]
WantedBy=timers.target
```

## Troubleshooting

### Common Issues

**Missing Slack credentials:**
```bash
export SLACK_BOT_TOKEN="xoxb-your-token"
export SLACK_CHANNEL="C1234567890"
```

**Permission denied:**
```bash
chmod +x change_reporter
```

**Git not found:**
- Ensure you're in a Git repository or use `--directory` to specify path
- The tool works with non-Git directories for filesystem monitoring only

**Large file uploads failing:**
- Files over 40MB (or `MAX_FILE_MB`) are skipped by default
- Use `--max` to limit number of uploads
- Check file content and exclude patterns

### Debug Mode
Add debug output by modifying the script or using verbose git commands:
```bash
git status --porcelain  # See what git detects
ls -la .fs_index.json   # Check if index exists
```

## License

This tool is provided as-is for monitoring and automation purposes. Modify as needed for your specific use case.

## Contributing

Feel free to extend the functionality:
- Add support for other notification platforms
- Implement additional file filtering options  
- Add configuration file support
- Enhance diff output formatting

---

**Note**: This tool is designed to be silent when no changes are detected, making it ideal for automated monitoring where you only want notifications when something actually changes.