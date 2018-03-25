### Signs to join arenas

Edit your `<arena name>.yml` file and set all join sign locations in here:
```YML
  JoinSigns:
    # Do you want joinsigns to be enabled? (Support for Multiworld servers only!)
    enabled: true
    # Syntax: "WORLD;X-coordinate;Y-coordinate;Z-coordinate" | Example: "world;127;64;-25"
    # (If no Fallback is provided, players will be kicked when the game ends.)
    Locations:
      - "world;0;64;0"
      - "world;0;64;1"
      - "world;0;64;2"
```
Please mind that you need to place the sign by hand before entering the location in the list.