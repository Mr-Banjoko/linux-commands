## How to find the absolute path to any file
```
find / -type f -name "filename.txt" 2>/dev/null
```
#### * -type f → look for files (use -type d for directorie
#### * name → match the exact filename (case-sensitive; use -iname for case-insensitive)
#### * 2>/dev/null → hide “Permission denied” errors
