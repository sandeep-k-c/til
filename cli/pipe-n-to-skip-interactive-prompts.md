# Pipe "n" to skip interactive prompts in CLI tools

Many CLI tools that ask "Are you sure? [y/n]" can be safely previewed by piping `n`:

```bash
echo "n" | some-cli dangerous-command > /tmp/preview.txt 2>&1
```

This lets you capture the full preview output without actually applying anything. Review the file, then run with `--yes` if it looks good.

Useful pattern for any CLI that has a confirmation step before mutations.
