# Halo PC|CE - Lua Scripts for Phasor V2+ and SAPP
    Description:
    This is a progression based game.
    Player's will advance thru a ranking system consisting of rank levels 1 to 10 (large maps) and rank levels 1 to 6 (small maps).
    Each level will assign the player with a new weapon + weapon damage multipliers + a different amount of grenades.

    There are three ways to level up.
    [1]: Meet the required kill threshold.
    Each level has a specific kill-threshold that will result in leveling up when met. The threshold is equal to your current level number.
    For example, assuming you're level 5, you will need 5 non-consecutive kills to progress to level 6.

    [2]: Capture a flag!
    You will level up automatically if you capture a flag.
    If you're progressing to a vehicle-based level and capture a flag, this script will teleport you outside the building
    to prevent you from becoming stuck in a wall or glitching out.

    [3]: Survive!
    If you survive for 3 minutes without dying, you will level up automatically (only applies to level's 1 thru 6)
    There is no progression timer for level's 7-10
    In addition to this, if you survive for 2 minutes without dying, you will be rewarded ammo + a random powerup, (camo/overshield)

    [!] CAUTION [!]
    Being meeled or committing suicide will result in moving down a Level!

    ** MELEE **
    All weapons will do four times the normal melee damage.

    ** FLAG **
    If the flag is dropped, it will automatically respawn after 30 seconds.
    The current flag holder will get a speed boost.

    Large Maps:
    The first person to complete level 10 wins the game.
    Small Maps:
    The first person to complete level 6 wins the game.

    ** STATS SAVING **
    If you lag out, this script will save your previous statistics (on quit) and load them (on join) provided the game you were in hasn't finished.
    For example, assuming you're level 5 and you disconnect from the server, when you re-join you will return to level 5.

    --===========================================================================================================================================================================--
    -- Level Information --

    Your overall object: Cap, Kill ,Survive - the option is yours!
    --------------------------------------------------------------
    -->> Level 1:
    You will receive a Shotgun (w/no ammo) + 6 of each grenade
    Melee someone or blow them up with a grenade. Alternatively, cap a flag, or survive for 3 minutes without dying!
    Grenade Damage will do 4 times normal damage.

    -->> Level 2:
    You will receive an Assault Rifle + 240 bullets in the mag + 2 of each grenade
    Your assault rifle bullets will do 1.35x normal damage.
    Grenade Damage will do 4 times normal damage.

    -->> Level 3:
    You will receive a Pistol + 36 bullets in the mag + 2 Frag Grenades + 1 Plasma Grenade
    Your pistol bullets will do NORMAL DAMAGE.
    Grenade Damage will do 4 times normal damage.

    -->> Level 4:
    You will receive a Sniper Rifle + 12 bullets in the mag + 3 Frag Grenades + 1 Plasma Grenade
    Your sniper rifle bullets will do DOUBLE DAMAGE.
    Grenade Damage will do DOUBLE DAMAGE.

    -->> Level 5:
    You will receive a Rocket Launcher + 6 additional rockets + 1 of each grenade
    Your Rocket Launcher will do three times normal damage.
    Grenade Damage will do DOUBLE DAMAGE.

    -->> Level 6:
    You will receive a Plasma Cannon + 3 Frag Grenades + 1 Plasma Grenade
    Your Plasma Cannon will do DOUBLE DAMAGE.
    Grenade Damage will do DOUBLE DAMAGE.

    -->> Level 7:
    You will spawn in a Ghost - No weapons / Grenades, or Speed Boost.
    Your Ghost Bolt will do DOUBLE DAMAGE.
    If you get out of your vehicle you will be assigned a temporary weapon (shotgun by default) + 24 shotgun shells (no grenades)
    Type "/enter me" to re-enter your vehicle.

    -->> Level 8:
    You will spawn in a Rocket Hog as both the Driver and Gunner - No weapons / Grenades, or Speed Boost.
    Your Rocket Hog will do NORMAL DAMAGE.
    If you get out of your vehicle you will be assigned a temporary weapon (shotgun by default) + 24 shotgun shells (no grenades)
    Type "/enter me" to re-enter your vehicle.

    -->> Level 9:
    You will spawn in a Tank - No weapons / Grenades, or Speed Boost.
    Your Tank will do NORMAL DAMAGE.
    If you get out of your vehicle you will be assigned a temporary weapon (shotgun by default) + 24 shotgun shells (no grenades)
    Type "/enter me" to re-enter your vehicle.

    -->> Level 10:
    You will spawn in a Banshee - No weapons / Grenades, or Speed Boost.
    Your Banshee will do NORMAL DAMAGE.
    If you get out of your vehicle you will be assigned a temporary weapon (shotgun by default) + 24 shotgun shells (no grenades)
    Type "/enter me" to re-enter your vehicle.
    --===========================================================================================================================================================================--