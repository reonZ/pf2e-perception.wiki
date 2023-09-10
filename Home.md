# Rule Element

The module uses its own `Rule Element` to allow the modification of cover and visibility on tokens, this make it possible to handle features, feats and other effects that would modify those.

Remember that adding anything to class, background, heritage and ancestry features/feats directly will not remain if they are reset in any way (e.g. lowering the character's level and back again), because of that, it is strongly advised to add the rule elements to world features/feats, either by making custom ones or by duplicating the system's.

Here follows a list of rule elements and macros that can be useful to your world and to illustrate how it all works.

## Aim-Aiding Rune
add the following rule element
```json
{"key":"PF2ePerception","type":"cover","selector":"ignored","targets":"allies"}
```

## Blind Fight
Add the following rule elements to the feat
```json
{"key":"PF2ePerception","type":"visibility","selector":"noff"}
{"key":"PF2ePerception","type":"visibility","affects":"other","selector":"dc","targets":"concealed","value":0}
{"key":"PF2ePerception","type":"visibility","affects":"other","selector":"dc","targets":"hidden","value":5}
{"key":"PF2ePerception","type":"visibility","affects":"other","selector":"reduce","targets":"undetected","predicate":[{"or":["target:distance:5","origin:distance:5"]},{"or":[{"gte":["self:level","target:level"]},{"gte":["self:level","origin:level"]}]}]}
```

## Deny Advantage
Add the following rule element to the feat
```json
{"key":"PF2ePerception","type":"visibility","selector":"noff","predicate":[{"or":[{"gte":["self:level","target:level"]},{"gte":["self:level","origin:level"]}]}]}
```

## Faerie Fire
Create an effect and add the following rule elements to it
```json
{"key":"PF2ePerception","type":"visibility","selector":"noinvis"}
{"key":"PF2ePerception","type":"visibility","selector":"cancel","targets":"concealed","predicate":[{"not":"self:condition:invisible"}]}
```

### Faerie Fire (macro)
This macro will automatically find all the templates that were created by the spell Faerie Fire and apply the custom effect (created above) to the tokens inside the templates
```js
const UUID = 'UUID_OF_THE_CUSTOM_FAERIE_FIRE_EFFECT'
const api = game.modules.get('pf2e-perception').api
const templates = canvas.scene.templates.filter(template => {
    const { type, slug } = template.getFlag('pf2e', 'origin') ?? {}
    return type === 'spell' && slug === 'faerie-fire'
})

const tokens = []
for (const template of templates) {
    const templateTokens = api.template.getTemplateTokens(template)
    tokens.push(...templateTokens.filter(t => t.actor))
}

const source = (await fromUuid(UUID)).toObject()
setProperty(source, 'flags.core.sourceId', UUID)

for (const token of tokens) {
    const actor = token.actor
    const exists = actor.itemTypes.effect.some(e => e.sourceId === UUID)
    if (!exists) await actor.createEmbeddedDocuments('Item', [source])
}
```

## Methodical Debilitations
Create an effect for the second part of the feat and add the following rule elements to it
```json
{"key":"PF2ePerception","type":"cover","selector":"ac","targets":["lesser","standard"],"value":0}
{"key":"PF2ePerception","type":"cover","selector":"ac","targets":["greater","greater-prone"],"value":2}
```

## Mounted Combat (macro)
create a script macro with the following content
```js
const uuid = 'Compendium.pf2e.other-effects.Item.9c93NfZpENofiGUp'
const mountee = canvas.tokens.controlled[0]?.actor
const mount = game.user.targets.first()

if (!mountee || !mount) {
    ui.notifications.error('You must select a token and target its mount.')
}

const exist = mountee.itemTypes.effect.find(i => i.sourceId === uuid)
if (exist) {
    exist.delete()
    return
}

const source = (await fromUuid(uuid)).toObject()
const rule = {
  "key": "PF2ePerception",
  "type": "cover",
  "selector": "ignore",
  "targets": mount.id
}

source.name += ` (${mount.name})`
source.system.rules.push(rule)
mountee.createEmbeddedDocuments('Item', [source])
```
To use it, select a token and target its mount then click on the macro, it will automatically add the `Effect: Mounted` to the selected token actor while adding the module's rule element which will ignore the mount from giving cover from and to the mounted actor.