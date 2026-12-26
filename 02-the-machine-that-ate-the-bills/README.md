# Story 2: The machine that ate the bills 🧾

50 hungry people, and the order machine is dead. It kept every bill since day one, and now it is 100% full.

**You will learn to:** see how full a server is, find the file that takes the most space, and remove it.

## 1. Make a mess

This creates a practice folder with one very big old file and one small new file.

```bash
mkdir -p ~/dosa-stall/story-02
cd ~/dosa-stall/story-02
dd if=/dev/zero of=old-bills.log bs=1024 count=51200
echo "order 42: masala dosa" > new-bills.log
```

`dd` writes 50 MB of nothing into `old-bills.log`, so there is really something to find.

## 2. Ask the machine how full it is

```bash
df -h .
```

Look at **Use%**. On a real server, 100% here means trouble. (`df` = disk free, `-h` = sizes that humans can read, `.` = the disk this folder is on.)

## 3. Find who ate the space

```bash
du -sh *
```

One file is much bigger than the other. That is your suspect. (`du` = disk usage.)

## 4. Remove the old bills, keep the new ones

```bash
rm old-bills.log
ls
```

Only `new-bills.log` should be left. Dinner is saved. 🎉

## Your turn

1. Create two files in the same folder: `monday.log` with 10 MB and `tuesday.log` with 30 MB.
2. Show their sizes with the **biggest file first**. (Hint: `sort` can help.)
3. Delete only the bigger one.

Stuck? See the [answers](answers.md).

## At work

Old log files filling the disk is a very common reason for a server to stop working. Before you delete anything on a real server, check what it is and whether somebody still needs it.
