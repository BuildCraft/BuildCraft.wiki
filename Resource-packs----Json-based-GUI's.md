Element types:

 - Text
   - Type : "buildcraftlib:text"
   - Values :
      - "text": Holds the text to be localized in the gui. This will be looked up in the localization files to find the final displayed text.
      - "expression": An alternate value to be used instead of "text". This is in the form of an expression, rather than a string literal. For example "15 + 8 + time" would display a single number, which is 23 plus the number of seconds that the gui has been opened for.
      - "pos": A position for the text. May either be given as an array ("pos": [ 15, "456 / 6.0" ]) or as an expression ("pos": "GuiPos.create(15, 456 / 6.0)"). Note that the expression must include the parent object.
      - "colour": The colour of the text, as an expression. (For example "colour": "0xFF_AA_33_00"). May be given as "color".
      - "centered": If true then the text will be centered on the x-axis relative to its position.

  - Image
    - Type: "buildcraftlib:drawable"
    - Values:
       - "area": The area (position and width and height) of where the image will be displayed.

// REST TODO
