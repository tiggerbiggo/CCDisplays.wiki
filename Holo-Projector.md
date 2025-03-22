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
        id            -- The unique ID of this primitive (integer)
        primitiveType -- Type of primitive (string)
        x , y , z     -- Position (float)
        rx, ry, rz    -- Rotation (float)
        sx, sy, sz    -- Scale (float)
        r, g, b, a    -- Color (0-255 integer)

    Arguments:

    params - A table representing the parameters for a new primitive;
        Mandatory Keys:
        primitiveType -- Type of primitive (string)

        primitiveType must be one of the values retrieved from `getPrimitiveTypes()`
        
        Optional Keys:
        x , y , z     -- Position (number), Defaults to 0
        rx, ry, rz    -- Rotation (number), Defaults to 0
        sx, sy, sz    -- Scale (number), Defaults to 1
        r, g, b, a    -- Color (0-255 number), Defaults to black (255 alpha, 0 rgb)
        offsetName    -- Name of an offset to bind this primitive to (string)

### replacePrimitive

    Description: Replaces an existing primitive shape. 
    The intent is to use this function with a table supplied by addPrimitive.
    If you want to create a custom table to send each time, 
    you must include an id key in the params table.
    
    Returns: table, consists of below keys, represents the values of a primitive
        id            -- The unique ID of this primitive (integer)
        primitiveType -- Type of primitive (string)
        x , y , z     -- Position (float)
        rx, ry, rz    -- Rotation (float)
        sx, sy, sz    -- Scale (float)
        r, g, b, a    -- Color (0-255 integer)

    Arguments:
    
    params - A table representing the parameters for an existing primitive;
        Mandatory Keys:
        primitiveType -- Type of primitive (string)
        id            -- The unique ID of this primitive

        primitiveType must be one of the values retrieved from `getPrimitiveTypes()`
        
        Optional Keys:
        x , y , z     -- Position (number), Defaults to 0
        rx, ry, rz    -- Rotation (number), Defaults to 0
        sx, sy, sz    -- Scale (number), Defaults to 1
        r, g, b, a    -- Color (0-255 number), Defaults to black (255 alpha, 0 rgb)
        offsetName    -- Name of an offset to bind this primitive to (string)

### addText

    Description: Adds a new text element to the projector
    
    Returns: A table representing the parameters for the newly added text element;
        id            -- The unique ID of this text element
        text          -- Text that will be displayed
        x , y , z     -- Position (number), Defaults to 0
        rx, ry, rz    -- Rotation (number), Defaults to 0
        sx, sy, sz    -- Scale (number), Defaults to 1
        r, g, b, a    -- Color (0-255 number), Defaults to black (255 alpha, 0 rgb)
        offsetName    -- Name of an offset to bind this primitive to (string)

    Arguments:

    params - A table representing the parameters for a new text element;
        Mandatory Keys:
        text -- Text to display, cannot be nil, can be empty ""
        
        Optional Keys:
        x , y , z     -- Position (number), Defaults to 0
        rx, ry, rz    -- Rotation (number), Defaults to 0
        sx, sy, sz    -- Scale (number), Defaults to 1
        r, g, b, a    -- Color (0-255 number), Defaults to black (255 alpha, 0 rgb)
        offsetName    -- Name of an offset to bind this primitive to (string)

### replaceText

    Description: Replaces a text element with a given ID
    
    Returns: A table representing the parameters for the updated text element;
        id            -- The unique ID of this text element
        text          -- Text that will be displayed
        x , y , z     -- Position (number), Defaults to 0
        rx, ry, rz    -- Rotation (number), Defaults to 0
        sx, sy, sz    -- Scale (number), Defaults to 1
        r, g, b, a    -- Color (0-255 number), Defaults to black (255 alpha, 0 rgb)
        offsetName    -- Name of an offset to bind this primitive to (string)

    Arguments:

    params - A table representing the parameters for the text element we should update;
        Mandatory Keys:
        text -- Text to display, cannot be nil, can be empty ""
        id            -- The unique ID of this text element
        
        Optional Keys:
        x , y , z     -- Position (number), Defaults to 0
        rx, ry, rz    -- Rotation (number), Defaults to 0
        sx, sy, sz    -- Scale (number), Defaults to 1
        r, g, b, a    -- Color (0-255 number), Defaults to black (255 alpha, 0 rgb)
        offsetName    -- Name of an offset to bind this primitive to (string)

### setOffset

    Description: Set or updates an offset, allowing elements to be grouped together
    
    Returns: boolean, whether or not the offset was set (KNOWN BUG: Returns false when failing, and nil when succeeding, should return true)
             string, the reason the offset was not set, nil if success

    Arguments:

    params - A table representing the parameters for the offset we should update;
        Mandatory Keys:
        offsetName    -- Name of this offset (string), cannot be nil, can be empty ""
        
        Optional Keys:
        x , y , z     -- Position (number), Defaults to 0
        rx, ry, rz    -- Rotation (number), Defaults to 0
        sx, sy, sz    -- Scale (number), Defaults to 1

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

### getPrimitiveTypes

    Description: Returns a list of primitive types which can be used
    Returns: table (List of strings)
    Arguments: None