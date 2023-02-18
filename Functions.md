# static dynamic classTranslation() 
- Explanation: Function to translate mechanics of the game, example, you need to calculate the player damage from the class 'archer' to the enemy.
- Params
> required BuildContext *context*;

> required List *values*;

> bool *isCharacterCreation*;

> bool *isIngamePlayerDamageCalculation*;

> bool *isIngamePlayerDefenceCalculation*;

# (Provider) void changeStats()
- Explanation: Void Function doesnt return nothing only change the player stats or the enemy if specified.
- Stats Params
> 'life';
> 'mana';
> 'armor';
> 'level';
> 'xp';
> 'strength';
> 'agility';
> 'intelligence';
> 'luck';

> 'elife';
> 'emana';
> 'earmor';
> 'elevel';

- Params

> required int|double *value*;

> required String *stats*;