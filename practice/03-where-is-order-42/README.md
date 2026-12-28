# Story 3: Where is order 42? 🍽️

Uncle has been waiting for one hour. Pod put order 42 somewhere "very, very safe" and forgot where.

**You will learn to:** see where you are, look around, walk into a folder, and find a lost file.

## 1. Build the stall

```bash
mkdir -p ~/dosa-stall/story-03
cd ~/dosa-stall/story-03
mkdir -p kitchen counter storeroom/shelf/lunchbox
echo "tomatoes" > kitchen/shopping-list.txt
echo "open at 9" > counter/note.txt
echo "one masala dosa for uncle" > storeroom/shelf/lunchbox/order-42.txt
```

On a server, every room is a **folder**, and rooms can have more rooms inside.

## 2. Where am I?

```bash
pwd
```

(`pwd` = print working directory: the folder you are standing in.)

## 3. Look around

```bash
ls
```

You should see three rooms: `counter`, `kitchen` and `storeroom`.

## 4. Walk in and look again

```bash
cd storeroom
ls
cd shelf/lunchbox
ls
cat order-42.txt
```

Found it! Now walk back three rooms. `..` means "the room outside this one".

```bash
cd ../../..
pwd
```

## 5. The fast way

What if there are a thousand rooms? Ask Linux to search them all.

```bash
find . -name "order-42.txt"
```

`.` means "start here", and `-name` is what to look for.

## Your turn

1. Make a new room called `rooftop` and put a file called `order-43.txt` in it.
2. Go into `storeroom/shelf`. From there, go to `rooftop` with **one** `cd` command.
3. Go back to `story-03` and find **every** order file with one `find` command.

Stuck? See the [answers](answers.md).
