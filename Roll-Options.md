# Blind-Fight
Add the following 3 `RollOption` to the feat
```json
{"key":"RollOption","domain":"all","option":"self:pf2perception:visibility:noff-self:all"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:concealed:dc:0"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:hidden:dc:5"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:visibility:reduce:undetected","predicate":[{"or":["origin:distance:5","target:distance:5"]},{"or":[{"gte":["self:level","target:level"]},{"gte":["self:level","origin:level"]}]}]}
```

# Faerie Fire
Create an effect and add the following 2 `RollOption` to it
```json
{"key":"RollOption","domain":"all","option":"self:pf2perception:visibility:seeinvis-self:all"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:visibility:reduce-self:concealed","predicate":[{"not":"self:condition:invisible"}]}
```
## Faerie Fire (macro)
This macro will automatically find all the templates that were created by the spell `Faerie Fire` and apply the custom effect (created above) to the tokens inside the templates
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

# Methodical Debilitations
Create an effect for the second part of the feat and add the following 4 `RollOption` to it
```json
{"key":"RollOption","domain":"all","option":"self:pf2perception:lesser:ac-self:0"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:standard:ac-self:0"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:greater:ac-self:2"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:greater-prone:ac-self:2"}
```

# Mounted Combat (macro)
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
    key: 'RollOption',
    domain: 'all',
    option: `self:pf2perception:cover:ignore:${mount.id}`,
}

source.name += ` (${mount.name})`
source.system.rules.push(rule)
mountee.createEmbeddedDocuments('Item', [source])
``` 
select a token and target its mount then click on the macro, it will automatically add the `Effect: Mounted` to the selected token actor while adding the module's rollOption which will ignore the mount from giving cover from and to the mounted actor.