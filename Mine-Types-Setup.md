So, you've just setup your mine now you need to setup your mine types in the config. I tried my hardest to make it as less confusing as possible for you all.

The following is how a mine type is setup
 
```yaml
  Test:
    file: "structure.dat"
    priority: 1
    resetTime: 5
    materials:
      STONE: 0.9
      COBBLESTONE: 0.1
    allowFlags:
      - "block-break"
    denyFlags:
      - "block-place"
```

This may look slightly complex but I'm here to break it down!

### Test
This is just the name of the mine type.

### file
This is the file name what you'll be using remember to add the .dat on the end!

### resetTime
This is just how often the mine will reset in minutes, I recommend about 5 for a medium sized mine.

### materials
These are the materials of which will go into your mine, make sure it can all add up to 1.0
You can go accurate up to 16 decimal places so if you really wanted to go accurate you can have a material with a 0.6680471609341275% of being in the mine, how cool is that?
