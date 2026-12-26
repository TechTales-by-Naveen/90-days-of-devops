# Story 3: answers

**1. A new room with a file in it**

```bash
cd ~/dosa-stall/story-03
mkdir rooftop
echo "two plain dosas" > rooftop/order-43.txt
```

**2. From the shelf to the rooftop with one command**

```bash
cd storeroom/shelf
cd ../../rooftop
pwd
```

Two rooms out (`../..`), then into `rooftop`.

**3. Find every order file**

```bash
cd ~/dosa-stall/story-03
find . -name "order-*.txt"
```

`*` means "anything", so this matches order 42, order 43 and all the others. Keep the quotes, so that `find` gets the `*` and not your terminal.

[Back to the exercise](README.md)
