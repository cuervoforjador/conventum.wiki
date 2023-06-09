# Entry points

* Playing weapon
  * selector: **_a.playWeapon_**
  * process: _helperSheetCombat_.**selectTargetsAndPlayWeapon**

* Playing skill as combat-action (example dodge)
  * selector: **_a.playSkill_**
  * process: _helperRolls_.**helperRolls**

* Playing spell
  * selector: **_a.playSpell_**
  * process: _helperSheetMagic_.**playSpell**

# Playing weapon Flow

### Targets dialog
_helperSheetCombat_.**selectTargetsAndPlayWeapon**
 * adds Combatants [action :: target.combatants]
 * adds Myself [action :: target.myself]
 * adds Last combatant played [action :: target.lastPlayed]
 * adds Last attacker [action :: target.lastAttacker]
 * adds Last defender [action :: target.lastDefender]


### Targeting
_helperSheetCombat_.**setTargetPlayWeapon**
 * updates encounter -> encounter.system.step.targets
 * updates user targets (in canvas)


### Evaluating weapon
_helperSheetCombat_.**playWeapon**
 * evaluates penalties and modifiers applied to **Combat skill**
 * evaluates penalties and modifiers applied to **Damage**
 * asks for leveld roll [action :: rolls.leveled]

### Rolling
_helperRolls_.**rollAction** <br>
    passed to rollsForAction (depending on whether it asks for levels)

### Evaluating the roll
_helperRolls_.**_rollsForAction** 
 * Localization applies if it has been specified in the encounter Step
 * Assess luck
 * Policy of critical successes and goofs
 * Action is consumed as step
 * Shows Chat message
   * _helperRolls_.**_getMessageRollForAction**
   * _helperMessages_.**chatMessage**

## First Combat Message

### Generating content
_helperRolls_.**_getMessageRollForAction**

#### Actor Section
_helperRolls_.**_getMessageRoll_Actor**

#### Roll Bonifications
_helperRolls_.**_getMessageRoll_Bonif**

#### Roll Result
_helperRolls_.**_getMessageRoll_Result**

#### Action Section
_helperRolls_.**_getMessageAction**

#### Weapon Section
_helperRolls_.**_getMessageWeapon**

#### Spell Section
_helperRolls_.**_getMessageSpell**

#### Damage Section
_helperRolls_.**_getMessageDamage**

#### Targets stickers
_helperRolls_.**_getMessageTargets**

#### History/Help Tab
_helperRolls_.**_getMessageHelpTab**