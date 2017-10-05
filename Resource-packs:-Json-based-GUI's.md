Element types:

 - Text
    Displays a single line of localized text.
   - Type : "buildcraftlib:text"
   - Values :
      - "text": Holds the text to be localized in the gui. This will be looked up in the localization files to find the final displayed text.
      - "expression": An alternate value to be used instead of "text". This is in the form of an expression, rather than a string literal. For example "15 + 8 + time" would display a single number, which is 23 plus the number of seconds that the gui has been opened for.
      - "pos": A position for the text. May either be given as an array ("pos": [ 15, "456 / 6.0" ]) or as an expression ("pos": "GuiPos.create(15, 456 / 6.0)"). Note that the expression must include the parent object.
      - "colour": The colour of the text, as an expression. (For example "colour": "0xFF_AA_33_00"). May be given as "color".
      - "centered": If true then the text will be centered on the x-axis relative to its position.

  - Image
    Displays a single image.
    - Type: "buildcraftlib:drawable"
    - Values:
       - "area": The area (position and width and height) of where the image will be displayed. Either as an array (first is the x position, second is y position, third is width, forth is height, e.g. "area": [4, 5, 2, 3]), or as two seperate arrays ("pos": [4, 5], "size": [ 2, 3 ]
       - "source.area": The area (position, width, and height) for where the image will be taken from. Defined in the same way as "area". Defaults to the entire image. The values are between 0 and 16 (if its a sprite), or 0 and 256 (if its a texture)
       - "source.sprite": The sprite to take the image from. This will divide the area by 16 (regardless of actual texture size).
       - "source.texture": The same as "source.sprite", but instead divides the area by 256 (regardless of actual texture size).

  - Help
    While the help ledger is open it displays a rectangle at the given position, and the help text when that element is hovered over.
    - Type: "buildcraftlib:help"
    - Values:
       - "area": The area to surround

// REST TODO
