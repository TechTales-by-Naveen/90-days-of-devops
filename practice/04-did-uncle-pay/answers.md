# Story 4: answers

**1. Count uncle's bills**

```bash
cd ~/dosa-stall/story-04
grep -c "uncle" bills.txt
```

The answer is **2**. `-c` counts the matching lines.

**2. Who has not paid?**

```bash
grep "NOT PAID" bills.txt
```

Ravi and Meena. Somebody should talk to them.

**3. Ignore capital letters**

```bash
grep -i "UNCLE" bills.txt
```

`-i` means "ignore case", so `uncle`, `Uncle` and `UNCLE` all match.

[Back to the exercise](README.md)
