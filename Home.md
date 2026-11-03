## How do I submit a mod?

1. Upload your files to a release on your own GitHub repository.
2. Fork this repository.
3. Add an entry for your mod to `index.json`.
4. Open a pull request.

Your files stay on your repository. This repository only holds the list.

## What is a mod?

A folder that the launcher installs to `cod25/kronos/mods/<id>/`. The game loads it on top of Kronos:

- Scripts in `scripts/` load like `custom_scripts`.
- Lua in `lua/` loads like `kronos/Assets/Lua`. Files ending in `_post.lua` run after the menus load.
- Images in `images/` load like `kronos/Assets/Images`.

A mod can never replace a Kronos file. If a mod file has the same name as a Kronos file, the mod's copy is skipped.

## What files can a mod have?

Only these, where `<name>` is lowercase letters, numbers and `_`:

| File | Required |
|---|---|
| `mod.json` | Yes |
| `scripts/<name>.gsc` | No |
| `lua/<name>.lua` | No |
| `images/<name>.png` | No |

Anything else is rejected.

## What goes in mod.json?

```json
{
    "name": "My Weapons",
    "author": "you",
    "version": "1"
}
```

`name` is what the Library page and the in-game Mods menu show.

## What can the id be?

Lowercase letters, numbers and `_`, up to 64 characters. It is the folder the mod installs to, for example `my_weapons`.

## What types are there?

| Type | Use it for |
|---|---|
| `script` | Mods that are mostly GSC |
| `ui` | Menu and HUD changes in Lua |
| `assets` | Image and icon packs |

The type only sets the tag on the card. Every type installs the same way.

## What does an entry look like?

```json
{
    "id": "my_weapons",
    "type": "script",
    "name": "My Weapons",
    "author": "you",
    "version": "1",
    "description": "One or two sentences about the mod.",
    "image": "https://github.com/you/your-repo/releases/download/v1/preview.png",
    "files": [
        {
            "name": "mod.json",
            "size": 74,
            "hash": "",
            "urls": [
                "https://github.com/you/your-repo/releases/download/v1/mod.json"
            ]
        },
        {
            "name": "scripts/my_weapons.gsc",
            "size": 18331,
            "hash": "",
            "urls": [
                "https://github.com/you/your-repo/releases/download/v1/my_weapons.gsc"
            ]
        }
    ]
}
```

- `name` is the title shown on the card.
- `description` is shown on the card and in the details. Keep it short.
- `size` is the file size in bytes.
- Leave `hash` empty. It is filled in with the file's SHA-256 when your submission is reviewed.
- Every link must be a direct `https://` download. GitHub release links work. Google Drive, Mega and similar links do not.
- Ship GSC as `.gsc` source. The game compiles it when it loads.

## What should the preview image be?

A PNG or JPG, 16:9, no larger than 16 MB. 1920x1080 or 1280x720 is ideal. Use an in-game screenshot.

## My file is bigger than 2 GB. What do I do?

GitHub releases do not allow files of 2 GB or more. Split the file into parts under 1.9 GB and upload every part. List the parts in order under `urls`:

```json
{
    "name": "images/my_pack.png",
    "size": 2200000000,
    "hash": "",
    "urls": [
        "https://github.com/you/your-repo/releases/download/v1/my_pack.png.001",
        "https://github.com/you/your-repo/releases/download/v1/my_pack.png.002"
    ]
}
```

The launcher downloads the parts and joins them back into one file.

## How do I split a file?

Use 7-Zip (free, https://www.7-zip.org).

1. Open 7-Zip and go to the folder with your file.
2. Right click the file and choose Split file.
3. In "Split to volumes, bytes", type `1900M`.
4. Click OK.

7-Zip makes `<file>.001`, `<file>.002` and so on in the same folder. Upload all of them to your release and list them in order under `urls`. Do not zip or rename the parts.

`size` is still the size of the original file, not of a part.

## Can I list something that is not released yet?

Yes. Leave out `files` and give an `image`. The Workshop shows it with a COMING SOON tag and it cannot be installed. Add `files` in a later pull request when it is ready.

```json
{
    "id": "my_weapons",
    "type": "script",
    "name": "My Weapons",
    "author": "you",
    "description": "One or two sentences about the mod.",
    "image": "https://github.com/you/your-repo/releases/download/v1/preview.png"
}
```

## How do I update my mod?

Make a new release with the new files, then open a pull request that changes your entry: new `version`, new links, new sizes. Players who have the old version see UPDATE in the Workshop and only download the files that changed.

## Can I change the files after my submission is accepted?

No. Every file has a hash. If a file changes, it no longer matches and the launcher will refuse to install it. Submit an update instead.

## What gets a submission rejected?

- Files that are not on the list above.
- A missing `mod.json`.
- Links that are not direct `https://` downloads.
- An id that clashes with an existing entry.
- A mod that does not load, or that breaks Kronos.
