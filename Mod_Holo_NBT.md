# Modder documentation: Holo Projector NBT Structure

The below is the structure of NBT elements in a holo projector.

	{
		elements = [
			{
				holoType = "TEXT",
				text = <text>,
				r = <r>,
				g = <g>,
				b = <b>,
				a = <a>,
				x, y, z, rx, ry, rz, sx, sy, sz,
				offsetName = <offsetName>
			},
			{
				holoType = "PRIMITIVE",
				primitiveType = <primitiveType>,
				r = <r>,
				g = <g>,
				b = <b>,
				a = <a>,
				x, y, z, rx, ry, rz, sx, sy, sz,
				offsetName = <offsetName>
			}
		],
		offsets = {
			[<offsetName>] = {
				x, y, z, rx, ry, rz, sx, sy, sz
			}
		},
		offsetBindings = {
			[<offsetName>] = {
				[<playerName>] = [<bindingType>,<bindingType>, ... ]
			}
		}
	}