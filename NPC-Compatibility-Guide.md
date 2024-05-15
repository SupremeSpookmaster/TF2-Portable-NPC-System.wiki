Something you will find if you are running the Portable NPC System on a heavily-modded server is that many old and/or poorly-coded plugins were written with only clients in mind, and will therefore not work against NPCs. This brief guide is meant to outline how to make these plugins compatible with NPCs, so that they work against them just like they would work against a player.

# *Custom Damage Sources*
The most common errors with NPC compatibility stem from custom damage sources being unable to hit entities. This is a very simple fix, which I will show using a generic explosion as an example:
<details>
<summary>Click here for an example of an incompatible explosion script.</summary>

```sourcepawn
void MyGenericExplosion(float groundZero[3], float radius, float damage, TFTeam targetTeam, int attacker)
{
    for (int i = 1; i <= MaxClients; i++)
    {
        if (!IsValidMulti(i))    //For the sake of this example, we will just assume "IsValidMulti" is a stock which checks if the client is both valid and alive.
            continue;
        if (TF2_GetClientTeam(i) != targetTeam)
            continue;

        float vicLoc[3];
        GetClientAbsOrigin(i, vicLoc);

        if (GetVectorDistance(vicLoc, groundZero) <= radius && HasLineOfSight(groundZero, vicLoc))
            SDKHooks_TakeDamage(i, attacker, attacker, damage, DMG_BLAST);
}

bool HasLineOfSight(float pos1[3], float pos2[3])
{
    Handle trace = TR_TraceRayFilterEx(pos1, pos2, MASK_SHOT, RayType_EndPoint, LOSCheck_IgnorePlayers);
    bool clear = !TR_DidHit(trace);
    delete trace;
    return clear;
}

bool LOSCheck_IgnorePlayers(entity, contentsMask, target)
{	
    return entity == 0 || entity > MaxClients;
}
```

</details>

**The above script will work as intended against clients, but it fails to hit entities. This means it cannot hit the engineer's buildings and, as is relevant to this guide, cannot hit NPCs. How do we fix this?**

<details>
<summary>Click here to see an edited version of the above script, which should now be compatible with NPCs.</summary>

```sourcepawn

void MyGenericExplosion(float groundZero[3], float radius, float damage, TFTeam targetTeam, int attacker)
{
    for (int i = 1; i <= 2048; i++)
    {
        if (!IsValidEntity(i))
            continue;

        if (i <= MaxClients && !IsValidMulti(i)) //Again, for the sake of this example, we will just assume "IsValidMulti" is a stock which checks if the client is both valid and alive.
            continue;

        if (!HasEntProp(i, Prop_Send, "m_iTeamNum"))
            continue;

        if (view_as<int>(targetTeam) != GetEntProp(i, Prop_Send, "m_iTeamNum"))
            continue;

        float vicLoc[3];
        GetEntPropVector(i, Prop_Data, "m_vecAbsOrigin", vicLoc);

        if (GetVectorDistance(vicLoc, groundZero) <= radius && HasLineOfSight(groundZero, vicLoc))
            SDKHooks_TakeDamage(i, attacker, attacker, damage, DMG_BLAST, _, _, _, false);
}

bool HasLineOfSight(float pos1[3], float pos2[3])
{
    Handle trace = TR_TraceRayFilterEx(pos1, pos2, MASK_SHOT, RayType_EndPoint, LOSCheck_IgnoreValidTargets);
    bool clear = !TR_DidHit(trace);
    delete trace;
    return clear;
}

bool LOSCheck_IgnoreValidTargets(entity, contentsMask, target)
{	
    return !EntityIsValidTarget(target);
}

bool EntityIsValidTarget(int target)
{
    if (entity == 0 || !IsValidEntity(target))
        return false;

    char classname[255];
    GetEntityClassname(target, classname, sizeof(classname));

    //There is likely a cleaner way of doing this, but it is not relevant to our example:
    return (StrContains(classname, "npc") != -1 || StrContains(classname, "base_boss") != -1 || StrContains(classname, "physics") != -1 ||
    StrContains(classname, "teleporter") != -1 || StrContains(classname, "sentrygun") != -1 || StrContains(classname, "dispenser") != -1);
}
```

</details>

**With the provided edits, our generic explosion script should now be compatible with NPCs. As a nice bonus, it is also compatible with the engineer's buildings as well as physics props! But what exactly did we change?**

1. We replaced all of our client-specific checks (EX: IsValidMulti, GetClientAbsOrigin) with ones which work for all entities (EX: IsValidEntity, GetEntPropVector).
2. We expanded the explosion's `for` loop to cycle through all entities and not just players.
3. We check each victim's team by grabbing `m_iTeamNum` instead of using `TF2_GetClientTeam`.
4. We expanded our line-of-sight check to allow all entities which we want to be able to be hit, namely NPCs and buildings.
5. We set the `bypassHooks` parameter of `SDKHooks_TakeDamage` to `false`. If you forget this, your custom damage source will never be able to damage NPCs, even if everything else is perfect. This is a tiny, easily-forgotten detail but it can ruin everything, so don't forget it!

This approach can be taken with *all* custom damage sources, not just explosions, as the four steps above apply to everything.