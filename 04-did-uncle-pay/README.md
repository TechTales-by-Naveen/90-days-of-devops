# Story 4: Did uncle pay? 🧾🧾🧾

Uncle says he already paid. Pod kept all 5,000 bills, and Deepu wants to read every single one.

**You will learn to:** look inside a file, search it, and count what you find.

## 1. Print 5,000 bills

```bash
mkdir -p ~/dosa-stall/story-04
cd ~/dosa-stall/story-04
for i in $(seq 1 5000); do echo "bill $i: guest-$i paid 50"; done > bills.txt
echo "bill 5001: uncle paid 50" >> bills.txt
echo "bill 5002: ravi NOT PAID" >> bills.txt
echo "bill 5003: uncle paid 50" >> bills.txt
echo "bill 5004: meena NOT PAID" >> bills.txt
```

`>` writes to a new file. `>>` adds a line to the end.

## 2. How many bills are there?

```bash
wc -l bills.txt
```

(`wc` = word count, `-l` = count lines.)

## 3. Look at only a few

`cat bills.txt` would show all of them, like Deepu reading all night. Look at the first and last few instead.

```bash
head -n 5 bills.txt
tail -n 5 bills.txt
```

## 4. Ask for only what you need

```bash
grep "uncle" bills.txt
```

There it is, in less than a second. Did uncle pay? Yes. **Twice!** He wants two more dosas now.

## Your turn

1. Count uncle's bills **without** counting them yourself.
2. Who has **not** paid? Show only those bills.
3. Search for `UNCLE` in capital letters and still find uncle.

Stuck? See the [answers](answers.md).

## At work

This is how engineers find errors quickly. A server can write thousands of lines of messages, and `grep "error"` shows only the ones that matter.
