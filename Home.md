# Rule Element

The module uses its own `Rule Element` to allow the modification of cover and visibility on tokens, this make it possible to handle features, feats and other effects that would modify those.

Remember that adding anything to class, background, heritage and ancestry features/feats directly will not remain if they are reset in any way (e.g. lowering the character's level and back again), because of that, it is strongly advised to add the rule elements to world features/feats, either by making custom ones or by duplicating the system's.

Here follows a list of rule elements and macros that can be useful to your world and to illustrate how it all works to make your own.

## Blind Fight
Add the following rule elements to the feat
```json
{"key":"PF2ePerception","type":"visibility","selector":"noff"}
{"key":"PF2ePerception","type":"visibility","affects":"other","selector":"dc","targets":"concealed","value":0}
{"key":"PF2ePerception","type":"visibility","affects":"other","selector":"dc","targets":"hidden","value":5}
```

## Faerie Fire
Create an effect and add the following rule elements to it
```json
{"key":"PF2ePerception","type":"visibility","selector":"noinvis"}
{"key":"PF2ePerception","type":"visibility","selector":"cancel","targets":"concealed","predicate":[{"not":"self:condition:invisible"}]}
```

