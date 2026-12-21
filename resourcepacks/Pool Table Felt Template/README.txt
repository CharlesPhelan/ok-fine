POOL TABLE - FELT TEMPLATE
==========================

You can paint your own felt for the pool table. It is ONE picture, the whole table seen from above, and
the mod puts it on every table. Paint a pattern, a logo, a photo, anything.

STEP BY STEP

  1. Turn this pack on:  Options > Resource Packs, click this pack to move it to the right, press Done.
  2. Open this file in any image editor and paint it:
         assets/pooltable/textures/block/felt_table.png
  3. In game, press F3+T to reload, then look at a table.
  4. Your colours look green? The table's dye tints the picture. To see your picture exactly as painted,
     copy examples/felt.json to  assets/pooltable/felt.json  in this pack, then press F3+T again.

The mod made this pack the first time it ran and never changes it again, so your edits are safe.
(Delete the folder and the game makes a fresh one next time.)

THE PICTURE   (assets/pooltable/textures/block/felt_table.png)

  The whole felt seen from above. The HEAD RAIL (the end you break from) is at the TOP of the picture, the
  foot rail (the end with the cue rack) at the bottom.
  It must be 3 wide and 5 tall (a portrait picture). The one that comes with the mod is 48 x 80 pixels, 16
  pixels to a block, but any size with the same shape works, and bigger is better for detail:
      48 x 80      96 x 160      480 x 800      960 x 1600 ...
  (Pictures as large as 960 x 1600 are tested and work.)

WHAT SHOWS AND WHAT IS COVERED

  The rails and the pockets sit on top of the felt and hide what is under them. The cushions (the rubber strip
  inside the rails) show your picture too, so paint them as part of it.
  guides/felt_guide.png is a map of this, the same size as felt_table.png:
      green = felt       dark green = cushion (shows your picture)       brown = rail (hidden)       black = pocket (hidden)
  guides/felt_guide_big.png is the same map 480 x 800, for bigger pictures.
  Put a guide on a layer above your painting while you work, then hide it. If it is a different size
  from your picture, scale it to match (use "nearest neighbour" so it stays sharp).
  guides/layout_guide.png is the same thing with labels, to look at.

USING A PHOTO

  1. Crop the photo to a portrait shape, 3 wide by 5 tall, with the top of the photo at the head rail.
  2. Resize it to 960 x 1600 (or 480 x 800, or any size of that shape).
  3. Save it as felt_table.png in the folder above.
  4. Copy examples/felt.json to assets/pooltable/felt.json (otherwise the dye tints the photo).
  5. Press F3+T in game. Use guides/felt_guide_big.png if you want to see what the rails will hide.

TRY THE EXAMPLE

  examples/example_felt.png is a finished picture (480 x 800, with its cushions painted too).
  examples/example_preview.png shows what it looks like on the table.
  To try it: copy example_felt.png over felt_table.png, copy examples/felt.json to
  assets/pooltable/felt.json, and press F3+T.

COLOUR

  The felt and cushions are tinted by the table's dye colour (undyed tables are green), so the picture that
  comes with the mod is light grey, with the cushion strip a little darker. If you keep the tint on, paint
  light, low-contrast pictures and any dye colour will work. With felt.json (step 4 above) every table shows
  your picture as painted, whatever dye it has.

OTHER TEXTURES

  The rail wood has its own textures (rail.png, rail_side.png ...); copy them from the mod's jar if you
  want to repaint those too.
