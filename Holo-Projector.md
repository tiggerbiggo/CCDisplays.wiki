# Holo Projector

The Holo-Projector currently cannot be crafted in survival, and must be given using `/give name "ccdisplays:holo_projector"`

## Usage

The Holo Projector is a peripheral, so you must wrap or find it in the usual way:

`peripheral.wrap("right")`
`peripheral.find("holo-projector")`

## Functions

### addText

    Description: Adds a new text element to the projector
    
    Returns: integer, Id of the given text added

    Arguments:

    String text - The text to display
    float x, y, z - The position to display the text relative to the centre of the projector block
    float rotation - The y rotation of the text
    float scale - The scale of the text
    int color - 32 bit RGBA color value

### replaceText

    Description: Replaces a text element with a given ID
    
    Returns: boolean, whether or not the text was replaced

    Arguments:

    int id - The ID of the text to replace
    String text - The text to display
    float x, y, z - The position to display the text relative to the centre of the projector block
    float rotation - The y rotation of the text
    float scale - The scale of the text
    int color - 32 bit RGBA color value

### setOffset

    Description: Set or updates an offset, allowing elements to be grouped together
    
    Returns: boolean, whether or not the offset was added

    Arguments:

    String offsetName - The name of the offset to add or replace
    float x, y, z - X, Y and Z position of the offset
    float rx, ry, rz - X, Y and Z rotation of the offset
    float sz, sy, sz - X, Y and Z scale of the offset
    
    Notes:
    This function will soon change to act similarly to addPrimitive, passing and returning a table.

### setTextOffset

    Description: Applies an offset to an existing text element
    
    Returns: boolean, whether or not the offset was applied

    Arguments:
    
    int id - The text id to apply the offset to
    String offsetName - The name of the offset to apply to the text
    
### setPlayerBinding

    Description: Adds a player binding modifier to an offset, allowing it to track a player's position or rotation
    
    Returns: boolean, whether or not the binding was applied

    Arguments:
    
    String offsetName - The name of the offset to add a modifier to
    String playerName - 