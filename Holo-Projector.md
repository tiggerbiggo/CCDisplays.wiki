# Holo Projector

The Holo-Projector currently cannot be crafted in survival, and must be given using `/give name "ccdisplays:holo_projector"`

## Usage

The Holo Projector is a peripheral, so you must wrap or find it in the usual way:

`peripheral.wrap("right")`
`peripheral.find("holo-projector")`

## Functions

### addText


`
Returns: integer, Id of the given text added

Arguments:

    String text - The text to display

    float x, y, z - The position to display the text relative to the centre of the projector block

    float rotation - The y rotation of the text

    float scale - The scale of the text

    int color - 32 bit RGBA color value
`

### 
