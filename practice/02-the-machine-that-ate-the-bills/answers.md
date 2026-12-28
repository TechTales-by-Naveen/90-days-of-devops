# Story 2: answers

**1. Create the two files**

```bash
cd ~/dosa-stall/story-02
dd if=/dev/zero of=monday.log bs=1024 count=10240
dd if=/dev/zero of=tuesday.log bs=1024 count=30720
```

10240 blocks of 1024 bytes = 10 MB. Three times as many = 30 MB.

**2. Biggest file first**

```bash
du -sh * | sort -rh
```

The `|` sends the list from `du` to `sort`. `-h` understands sizes like 10M and 30M, and `-r` turns the order around.

**3. Delete only the bigger one**

```bash
rm tuesday.log
ls
```

[Back to the exercise](README.md)
