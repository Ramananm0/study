# SH-01 — Shell / Bash Programming
**Module:** Shell Programming | **Time:** ~2 hours | **Level:** Beginner-Intermediate

---

## Learning Objectives
- Navigate and manage files from the terminal
- Write Bash scripts for automation
- Use variables, loops, conditions, functions
- Build embedded development scripts (build, flash, log)

---

## 1. Why Shell for an Embedded Engineer?

You will use shell scripts for:
- Automated build (compile, link, generate hex)
- Flash firmware (`st-flash`, `openocd`, `dfu-util`)
- Parse serial logs (`grep`, `awk`, `sed`)
- Batch process data from sensors
- CI/CD pipelines for firmware testing

Your 2 years of network engineering means you already use `ping`, `ssh`, `netstat`.
Shell scripting takes those skills further.

---

## 2. Basic Navigation

```bash
pwd             # print working directory
ls              # list files
ls -la          # long listing with hidden files
cd /path        # change directory
cd ~            # go to home
cd ..           # go up one level
cd -            # go to previous directory

mkdir mydir           # create directory
mkdir -p a/b/c        # create nested directories
rm file.txt           # delete file
rm -rf folder/        # delete folder recursively (be careful!)
cp src.c dst.c        # copy file
mv old.c new.c        # move/rename file
touch file.c          # create empty file

cat file.c            # print file contents
head -20 file.c       # first 20 lines
tail -20 file.c       # last 20 lines
tail -f log.txt       # follow file (useful for serial logs!)
less file.c           # scrollable view (q to quit)
```

---

## 3. Your First Script

```bash
#!/bin/bash
# ^^^ shebang: tells OS to use bash

# This script builds an STM32 project
echo "Building STM32 project..."

# Variables
PROJECT_NAME="terrain_bot"
BUILD_DIR="build"
TOOLCHAIN="arm-none-eabi-gcc"

# Make executable:  chmod +x build.sh
# Run it:           ./build.sh
```

```bash
# Save as build.sh, then:
chmod +x build.sh   # make executable
./build.sh          # run it
```

---

## 4. Variables

```bash
# Assign (no spaces around =)
name="Ramanan"
count=42
pi=3.14

# Use with $
echo "Hello $name"
echo "Count is: $count"
echo "Pi is: ${pi}"   # braces for clarity

# Command output into variable
current_date=$(date)
file_count=$(ls | wc -l)
echo "Date: $current_date"
echo "Files: $file_count"

# Arithmetic
a=10
b=3
result=$((a + b))     # 13
result=$((a * b))     # 30
result=$((a / b))     # 3 (integer)
result=$((a % b))     # 1

echo "10 + 3 = $result"

# Read user input
read -p "Enter firmware version: " version
echo "Building version: $version"
```

---

## 5. Conditionals

```bash
# if / elif / else
if [ condition ]; then
    commands
elif [ other_condition ]; then
    commands
else
    commands
fi

# File tests
if [ -f "main.c" ]; then
    echo "main.c exists"
fi
if [ -d "build" ]; then
    echo "build dir exists"
fi
if [ ! -d "build" ]; then
    mkdir build
    echo "Created build directory"
fi

# String comparison
status="OK"
if [ "$status" = "OK" ]; then
    echo "Status is OK"
fi
if [ "$status" != "ERROR" ]; then
    echo "No error"
fi

# Number comparison
count=5
if [ $count -gt 3 ]; then echo "greater than 3"; fi
if [ $count -lt 10 ]; then echo "less than 10";    fi
if [ $count -eq 5 ]; then echo "equals 5";         fi
if [ $count -ne 0 ]; then echo "not zero";         fi

# AND / OR
if [ -f "main.c" ] && [ -f "Makefile" ]; then
    echo "Both files exist"
fi
if [ $count -lt 0 ] || [ $count -gt 100 ]; then
    echo "Out of range"
fi

# Check command succeeded (exit code 0 = success)
if gcc main.c -o main; then
    echo "Compiled OK"
else
    echo "Compile FAILED"
    exit 1
fi
```

---

## 6. Loops

```bash
# for loop — iterate list
for file in *.c; do
    echo "Processing: $file"
done

# for loop — range
for i in {1..10}; do
    echo "Iteration $i"
done

# for loop — C-style
for ((i=0; i<5; i++)); do
    echo "i = $i"
done

# while loop
count=0
while [ $count -lt 5 ]; do
    echo "count = $count"
    count=$((count + 1))
done

# Loop over lines in a file
while IFS= read -r line; do
    echo "Line: $line"
done < "data.txt"

# Loop reading serial output
while true; do
    read -t 1 line
    echo "[$(date +%H:%M:%S)] $line"
done

# break and continue
for i in {1..10}; do
    if [ $i -eq 5 ]; then continue; fi   # skip 5
    if [ $i -eq 8 ]; then break; fi      # stop at 8
    echo $i
done
```

---

## 7. Functions

```bash
# Define a function
flash_firmware() {
    local hex_file="$1"   # local = scoped to function
    local device="$2"

    echo "Flashing $hex_file to $device..."
    st-flash --reset write "$hex_file" 0x08000000
    if [ $? -eq 0 ]; then
        echo "Flash SUCCESS"
        return 0
    else
        echo "Flash FAILED"
        return 1
    fi
}

# Call it
flash_firmware "build/firmware.hex" "/dev/ttyUSB0"

# Function with return value (via echo, not return)
get_file_size() {
    echo $(wc -c < "$1")
}

size=$(get_file_size "firmware.bin")
echo "Firmware size: $size bytes"
```

---

## 8. Text Processing — Essential for Logs

```bash
# grep — search for pattern
grep "ERROR" serial_log.txt          # find lines with "ERROR"
grep -n "ERROR" serial_log.txt       # with line numbers
grep -i "error" serial_log.txt       # case insensitive
grep -v "DEBUG" serial_log.txt       # lines WITHOUT "DEBUG"
grep -c "WARN"  serial_log.txt       # count matching lines
grep -r "TODO"  src/                 # search recursively in dir

# awk — column extraction
# Log format: "2024-01-15 14:23:01 ERROR UART timeout"
awk '{print $3}' log.txt             # print column 3 (ERROR/INFO/WARN)
awk '$3 == "ERROR" {print $0}' log.txt   # filter + print full line
awk '{sum += $4} END {print sum}' data.txt   # sum column 4

# sed — text substitution
sed 's/old/new/g' file.txt           # replace all "old" with "new"
sed -n '10,20p' file.txt             # print lines 10-20
sed '/^#/d' file.txt                 # delete comment lines

# cut — extract columns by delimiter
echo "temp,40.5,C" | cut -d',' -f2  # → 40.5
cat sensor.csv | cut -d',' -f1,3    # columns 1 and 3

# sort and uniq
sort log.txt | uniq -c              # count unique lines
sort -n numbers.txt                  # numeric sort

# Pipeline — chain commands
cat log.txt | grep "ERROR" | awk '{print $4}' | sort | uniq -c | sort -rn
# → count of each unique error message, sorted by frequency
```

---

## 9. Real Embedded Scripts

### Build Script
```bash
#!/bin/bash
# build.sh — build STM32 project

set -e   # exit on any error
set -u   # error on undefined variable

PROJECT="terrain_bot"
BUILD_DIR="build"
SRC_DIR="Core/Src"
TOOLCHAIN="arm-none-eabi-gcc"
FLAGS="-mcpu=cortex-m7 -mthumb -mfpu=fpv5-d16 -mfloat-abi=hard -O2"

echo "=== Building $PROJECT ==="
mkdir -p "$BUILD_DIR"

# Compile all .c files
for src in $SRC_DIR/*.c; do
    obj="$BUILD_DIR/$(basename ${src%.c}.o)"
    echo "CC $src"
    $TOOLCHAIN $FLAGS -c "$src" -o "$obj"
done

# Link
echo "Linking..."
$TOOLCHAIN $FLAGS $BUILD_DIR/*.o -o "$BUILD_DIR/$PROJECT.elf"

# Generate hex and bin
arm-none-eabi-objcopy -O ihex  "$BUILD_DIR/$PROJECT.elf" "$BUILD_DIR/$PROJECT.hex"
arm-none-eabi-objcopy -O binary "$BUILD_DIR/$PROJECT.elf" "$BUILD_DIR/$PROJECT.bin"

# Show size
arm-none-eabi-size "$BUILD_DIR/$PROJECT.elf"

echo "=== Build SUCCESS ==="
```

### Serial Log Monitor
```bash
#!/bin/bash
# monitor.sh — capture and timestamp serial output

PORT="${1:-/dev/ttyUSB0}"
BAUD="${2:-115200}"
LOG="logs/serial_$(date +%Y%m%d_%H%M%S).txt"

mkdir -p logs
echo "Monitoring $PORT at $BAUD baud. Log: $LOG"
echo "Press Ctrl+C to stop"

stty -F "$PORT" "$BAUD" raw   # configure serial port

while IFS= read -r line; do
    timestamp=$(date +%H:%M:%S.%3N)
    formatted="[$timestamp] $line"
    echo "$formatted"
    echo "$formatted" >> "$LOG"
done < "$PORT"
```

### Flash and Verify
```bash
#!/bin/bash
# flash.sh

HEX_FILE="build/terrain_bot.hex"

if [ ! -f "$HEX_FILE" ]; then
    echo "ERROR: $HEX_FILE not found. Run ./build.sh first."
    exit 1
fi

size=$(wc -c < "build/terrain_bot.bin")
echo "Firmware size: $size bytes ($(echo "$size / 1024" | bc) KB)"

echo "Flashing via ST-Link..."
st-flash --reset write "$HEX_FILE" 0x08000000

if [ $? -eq 0 ]; then
    echo "✓ Flash successful"
    echo "Restarting target..."
    st-flash reset
else
    echo "✗ Flash failed"
    exit 1
fi
```

---

## 10. Useful One-Liners for Embedded Work

```bash
# Monitor file changes in real time (useful for build output)
watch -n 1 'ls -la build/'

# Find large files (ROM/RAM analysis)
find . -name "*.o" -exec du -sh {} \; | sort -h

# Extract all #define values from header
grep "^#define" Core/Inc/main.h | awk '{printf "%-30s = %s\n", $2, $3}'

# Count lines of C code
find . -name "*.c" | xargs wc -l | tail -1

# Kill any process using a serial port
fuser -k /dev/ttyUSB0

# Convert binary to Intel HEX (hex dump)
xxd firmware.bin | head -20

# Show memory sections of ELF
arm-none-eabi-objdump -h build/firmware.elf

# Decode a crash address (from HardFault handler)
arm-none-eabi-addr2line -e build/firmware.elf 0x08003ABC
```

---

## Exercises

1. Write a script that compiles a single C file, runs it, and shows the output. If compilation fails, print the error and exit with code 1.

2. Write a log parser that reads `serial_log.txt` and outputs: total lines, number of ERRORs, number of WARNings, and the 5 most common error messages.

3. Write a script that watches a folder for new `.bin` files and automatically flashes them when one appears.

4. Write a Makefile (Bash-based) that only recompiles `.c` files whose corresponding `.o` is older than the source file.

---

## Key Takeaways

- `chmod +x` makes a script executable
- `set -e` stops script on first error — always use it
- `$()` runs a command and captures output
- `grep`, `awk`, `sed` are your log analysis tools
- Always test scripts on safe/dummy data before running on real hardware
- Shell scripts glue your embedded toolchain together

---

**Next:** SH-02 — Advanced Shell (regex, cron jobs, SSH automation)
