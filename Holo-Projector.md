# Holo Projector

The Holo-Projector currently cannot be crafted in survival, and must be given using `/give username ccdisplays:holo_projector`

Please note: Functions are likely to change.

## Usage

The Holo Projector is a peripheral, so you must wrap or find it in the usual way:

`peripheral.wrap("right")`
`peripheral.find("holo-projector")`

## Functions

### addPrimitive

    Description: Adds a new primitive shape to the projector
    
    Returns: table, consists of below keys, represents the values of a primitive
        x , y , z   -- Position
        rx, ry, rz  -- Rotation
        sx, sy, sz  -- Scale
        r, g, b, a  -- Color (0-255 integer)

    Arguments:

    type - name - description

    string - primitiveType - The type of the primitive to create. Must be one of the following values:
        "CUBE"      -- A cube
        "SPHERE"    -- A Sphere
        "CYLINDER   -- A Cylinder

    table - params - A table with any number of the below keys;
        x , y , z   -- Position (number)
        rx, ry, rz  -- Rotation (number)
        sx, sy, sz  -- Scale (number)
        r, g, b, a  -- Color (0-255 number)
        offsetName  -- Name of an offset to bind this primitive to (string)

### replacePrimitive

    Description: Replaces an existing primitive shape. 
    The intent is to use this function with a table supplied by addPrimitive.
    If you want to create a custom table to send each time, 
    you must include an id key in the params table.
    
    Returns: table, consists of below keys, represents the values of a primitive
        x , y , z   -- Position
        rx, ry, rz  -- Rotation
        sx, sy, sz  -- Scale
        r, g, b, a  -- Color (0-255 integer)

    Arguments:

    Type - Name(s) - Description

    string - primitiveType - The type of the primitive to create. Must be one of the following values:
        "CUBE"      -- A cube
        "SPHERE"    -- A Sphere
        "CYLINDER   -- A Cylinder

    table - params - A table with any number of the below keys (id is mandatory);
        id          -- ID of the primitive to update
        x , y , z   -- Position (number)
        rx, ry, rz  -- Rotation (number)
        sx, sy, sz  -- Scale (number)
        r, g, b, a  -- Color (0-255 number)
        offsetName  -- Name of an offset to bind this primitive to

### addText

    Description: Adds a new text element to the projector
    
    Returns: integer, Id of the given text added

    Arguments:

    Type   - Name(s)  - Description

    String - text     - The text to display
    float  - x, y, z  - The position to display the text relative to the centre of the projector block
    float  - rotation - The y rotation of the text
    float  - scale    - The scale of the text
    int    - color    - 32 bit RGBA color value

### replaceText

    Description: Replaces a text element with a given ID
    
    Returns: boolean, whether or not the text was replaced

    Arguments:

    Type   - Name(s)  - Description

    int    - id       - The ID of the text to replace
    String - text     - The text to display
    float  - x, y, z  - The position to display the text relative to the centre of the projector block
    float  - rotation - The y rotation of the text
    float  - scale    - The scale of the text
    int    - color    - 32 bit RGBA color value

### setOffset

    Description: Set or updates an offset, allowing elements to be grouped together
    
    Returns: boolean, whether or not the offset was added

    Arguments:

    Type   - Name(s)    - Description

    String - offsetName - The name of the offset to add or replace
    float  - x, y, z    - X, Y and Z position of the offset
    float  - rx, ry, rz - X, Y and Z rotation of the offset
    float  - sz, sy, sz - X, Y and Z scale of the offset
    
    Notes:
    This function will soon change to act similarly to addPrimitive, passing and returning a table.

### setTextOffset

    Description: Applies an offset to an existing text element
    
    Returns: boolean, whether or not the offset was applied

    Arguments:
    
    Type   - Name(s)    - Description

    int    - id         - The text id to apply the offset to
    String - offsetName - The name of the offset to apply to the text
    
### setPlayerBinding

    Description: Adds a player binding modifier to an offset, allowing it to track a player's position or rotation.
    Multiple bindings can be made for a single offset, and they are applied in order.
    
    Returns: boolean, whether or not the binding was applied

    Arguments:
    Type   - Name(s)      - Description
    String - offsetName   - The name of the offset to add a modifier to
    String - playerName   - The username of the player to bind to
    String - modifierType - The type of the modifier to apply. Must be one of the following values:
        "PLAYER_POSITION"   -- Maps to the player's position (Their feet)
        "HEAD_RELATIVE"     -- Moves upwards by the player's eye height (Changes when crouching)
        "HEAD_ROTATION"     -- Rotates based on the player's combined look direction
        "HEAD_ROTX"         -- Rotates based on the players X look direction
        "HEAD_ROTY"         -- Rotates based on the players Y look direction

### clear

    Description: Clears all elements, offsets and player bindings from the projector.
    Returns: Nothing
    Arguments: None