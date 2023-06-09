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
 * add Combatants [action :: target.combatants]
 * add Myself [action :: target.myself]
 * add Last combatant played [action :: target.lastPlayed]
 * add Last attacker [action :: target.lastAttacker]
 * add Last defender [action :: target.lastDefender]


### Targeting
_helperSheetCombat_.**setTargetPlayWeapon**
 * updates encounter -> encounter.system.step.targets
 * updates user targets (in canvas)


### Evaluating weapon
_helperSheetCombat_.**playWeapon**