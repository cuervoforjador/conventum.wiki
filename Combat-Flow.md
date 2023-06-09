# Entry points

* Playing weapon
  * selector: **_a.playWeapon_**
  * process: _helperSheetCombat_.**selectTargetsAndPlayWeapon**(_actor, action, weaponID_)

* Playing skill as combat-action (example dodge)
  * selector: **_a.playSkill_**
  * process: _helperRolls_.**helperRolls**(_actor, path, leveled, formula, actionID_)

* Playing spell
  * selector: **_a.playSpell_**
  * process: _helperSheetMagic_.**playSpell**(_actor, spellID_)

# Playing weapong Flow

>Targets Dialog
>>Targeting <br>
  helperSheetCombat.**setTargetPlayWeapon**(_actor, targetActorId, action, weaponID_ )
>>>Evaluating weapon <br>
  helperSheetCombat.**playWeapon**