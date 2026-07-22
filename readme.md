# Camera Control

**Camera Control** is a Minecraft Bedrock Edition behavior pack that adds two custom commands for controlling a player's camera from operators or command blocks.

The pack provides a simple interface for placing a player's camera at an exact position with a specified rotation and field of view, making it ideal for cutscenes, cinematics, spectator viewpoints, adventure maps, and minigames.

## Requirements

* Minecraft Bedrock Edition **1.21.70** or newer
* Cheats enabled

## Installation

1. Import the `.mcpack` into Minecraft.
2. Enable the behavior pack on your world.
3. Ensure the required experimental features are enabled.
4. Enable cheats.

## Commands

### `/setcamera`

Sets one or more players' cameras to an exact position, rotation, and field of view.

**Syntax**

```text
/setcamera <players> <position> <pitch> <yaw> <fov>
```

**Parameters**

| Parameter  | Description                                         |
| ---------- | --------------------------------------------------- |
| `players`  | Target player selector.                             |
| `position` | Camera position (`x y z`).                          |
| `pitch`    | Vertical camera rotation in degrees.                |
| `yaw`      | Horizontal camera rotation in degrees.              |
| `fov`      | Camera field of view from **1** to **179** degrees. |

**Examples**

```mcfunction
/setcamera @p 100 64 100 0 180 70
```

```mcfunction
/setcamera @a[tag=cutscene] 250.5 82 -40 -15 90 60
```

---

### `/clearcamera`

Restores one or more players' normal camera and resets their field of view.

**Syntax**

```text
/clearcamera <players>
```

**Examples**

```mcfunction
/clearcamera @p
```

```mcfunction
/clearcamera @a[tag=cutscene]
```

## Permissions

Both commands are available to:

* Server operators
* Command blocks

## Notes

* The camera is placed using Minecraft's **Free Camera**.
* The player's position is **not** changed.
* The player's camera rotation is set using the supplied pitch and yaw values.
* Clearing the camera restores the normal player view and default field of view.

## License

This project is provided as-is. Feel free to include it in your worlds and projects. Attribution is appreciated.
