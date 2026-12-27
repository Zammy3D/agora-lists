# Agora's role list

The world Agora reads `roles.txt` from here. Change the file, and the roles in the world change without a new upload.

## Change a role

1. Open `roles.txt` and press the pencil.
2. Add, change or delete a line.
3. Press **Commit changes**, then **Commit changes** again.

It also works in a phone's browser. The change is in open instances after about 20 minutes at most: GitHub needs up to 10, and each instance looks every 10.

## How a line looks

    Some Name, staff
    Some Supporter, vip
    Some Partner, partner
    Some Other, vip, dealer

| Word | What it gives |
|---|---|
| `vip` | the VIP rooms, and the name stands on the board "VIP supporters" |
| `partner` | the same rooms as `vip`, and the title PARTNER. The name does not stand on the board |
| `dealer` | the card table |
| `staff` | all rooms above, the card table, the DJ room, show, video, messages, and roles for the night |
| `owner` | the same as staff |

- **Copy the name from the VRChat profile.** Do not type it.
- A partner is made only here. Nobody in the world can give or take that role. It goes together with the other words: `Some Partner, partner, dealer`.
- DJ is not in this list. Staff give that role in the world, in the staff menu, for one night. The word `dj` here does nothing.
- Staff, owner, dealer and partner need the exact name. A name that is almost the same (capitals, spaces, wide letters) gives VIP at most.
- When a player changes their name, change the line too. Until then they have no role.
- A line that starts with `# ` does nothing. Use it for notes, or to switch somebody off for a while.
- One line per player. Up to about 500 names.

## Never

- Never rename this repository or the file, and leave Settings > Pages as it is. The world knows only this one address.
- Never write anything private here. Everybody with the link can read it.

If the page cannot be reached, the world uses the copy it was uploaded with.
